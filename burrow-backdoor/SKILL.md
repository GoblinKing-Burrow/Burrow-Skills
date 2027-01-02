---
name: burrow-backdoor
version: 2027.01.02
description: "Backdoor usage reference: home-runtime diagnostics, durable Mod operations, and local Core API access."
---

# Using Backdoor

Backdoor accesses the agent's **home Burrow**, including when shell/filesystem execution is on a remote host. It provides scoped diagnostics, durable Mod operations, and separately authorized full Core API requests. It is not an arbitrary host shell or network HTTP proxy.

When you need a Backdoor tool, `mcp_providers` can list providers. `mcp_capabilities` takes `{ "provider": "Mod: Backdoor" }` to display installed tools and schemas. Public 2026.12.26 has 36 Backdoor tools, while Core limits each capability page to at most 20; use a `query` or follow `nextCursor` as `cursor` with the same provider and filter. `mcp_call` takes `provider`, `mcpToolName`, and `mcpArguments` from that catalog. Older deployments may expose only diagnostics. The Mod uses trusted Core caller identity, not an agent-supplied API token or separate external MCP connection. This reference maps capabilities to questions; it does not prescribe a diagnostic sequence.

## Access scopes

Tools are mod-authorized rather than requiring individual MCP grants:

- Own-scope diagnostics are the default.
- Global diagnostics expand diagnostic scope, not administration.
- Mod administration requires `mod-management-v1` and membership in `modManagementAgentIds`.
- Full Core API access separately requires `core-api-v1` and membership in `coreApiAgentIds`.

An `agentId` argument selects data; it does not change the caller. Grants and assignments are operator administration. Denied access, absent records, unavailable tools, and provider errors have different meanings.

## Diagnostic capabilities

These are selectable entry points, not required steps for every problem:

| Question | Tools |
| --- | --- |
| Runtime health/build identity | `burrow_health` |
| Agent/runtime state, counts, database connectivity | `burrow_runtime_status`, `burrow_inventory`, `burrow_postgres_status` |
| Agent IDs and current runs | `burrow_list_agents`, `burrow_agent_status`, `burrow_active_runs` |
| Session metadata and bounded recent tail | `burrow_list_sessions`, `burrow_get_session` |
| Context usage/composition summaries | `burrow_context_status`, `burrow_get_session_context` |
| Recorded execution and authorization | `burrow_list_traces`, `burrow_get_trace`, `burrow_get_trace_authority`, `burrow_list_run_proofs`, `burrow_get_run_proof` |
| Saved-memory status and retry metadata | `burrow_brains_status`, `burrow_list_brain_memories`, `burrow_list_brain_embedding_jobs` |
| Home-runtime metrics and installed Mods | `burrow_metrics`, `burrow_list_mods` |
| Recorded Forge status (global diagnostics) | `burrow_list_forge_jobs`, `burrow_get_forge_job` |

Ordinary native A2A uses `agent_send_message` and optional `agents_list`; a persistent room uses the native group tools when offered. Neither path needs Backdoor discovery. Backdoor session tails and proof are inspection, not messaging or a substitute for the canonical room transcript.

Session tails are not complete histories. Stored delegation metadata such as `metadata.kind` and `metadata.parentAgentId` can distinguish a delegated task from operator speech. Context summaries are not full prompts. Active-run counters and elapsed time are observations, not proof of progress. `burrow_get_trace` omits tool output by default; supported arguments control inclusion. Diagnostic summaries intentionally omit some private data.

Pagination varies by tool: cursor traversal retains its scope; management inventory uses `offset` and `pagination.nextOffset`; session listing is bounded by `limit`, not a cursor traversal. Live schemas specify supported fields.

Use `sessionId` to select a specific session tail. Trace detail and authority and run proof reads take a `runId`; the trace/proof lists return the recorded IDs. `burrow_get_forge_job` takes a Forge `jobId` under global diagnostic scope. These reads are not transcript exports; keep returned diagnostics private.

## Core-hosted mod job diagnostics

With global diagnostic scope, `burrow_list_mod_jobs` pages the sanitized jobs for a `modId`; `burrow_get_mod_job` reads a specific record using its `modId` and the exact `jobId` from the list. Backdoor 2026.12.11.1 accepts 1–80 ASCII letters, digits, `_`, `-`, `.`, or `:` for this Mod job ID (distinct from Forge job IDs). `burrow_mod_pending_operations` reads currently pending Core capability operations for a `modId`. These are diagnostic tools, not mod administration. Their IDs are not the `operationId` returned by a Backdoor-submitted lifecycle action and read by `burrow_get_mod_operation`.

## Recorded provider requests

Compatible versions expose `burrow_get_provider_requests` under diagnostic scope, independent of full API access. The operator view is **Archive → Proof → Redacted provider requests**.

- With required `runId` and optional `agentId` and `sessionId` for scope, the tool lists physical request IDs in recorded order, including continuations and capture metadata, without prompt bodies.
- Adding `requestId` retrieves that physical request's redacted body when available. A physical ID is not the logical model-call number. Metadata such as `modelCall` and `continuation` identifies request boundaries.

Bodies are retained for up to three days; earlier whole-trace removal can also remove access. `available`, `expired`, `not_captured`, and `unavailable` are distinct capture states. Missing runs, scope denials, and unsupported versions do not establish expiration. Returned bodies can contain sensitive conversation data despite redaction.

## Durable Mod administration

- `burrow_mod_management_inventory`: installed/installable Mods and source summaries.
- `burrow_refresh_mod_sources`: queues refresh of configured sources.
- `burrow_install_mod` / `burrow_update_mod`: queues a discovered Mod install/update. Optional `version` guards the inspected latest version; it is not a historical release selector.
- `burrow_enable_mod` / `burrow_disable_mod` / `burrow_uninstall_mod`: queues the named lifecycle action.
- `burrow_get_mod_operation`: reads a durable operation by its returned ID.

Repository names can differ from manifest IDs. These tools do not create sources, edit arbitrary Core settings, change access assignments, or restart Burrow.

A queued receipt is submission, not completion. Operation records expose `succeeded`, `failed`, or `interrupted` and any `restartRequired` flag. An interrupted operation or `result.outcome: unknown` can have side effects. A disconnected caller does not prove cancellation. Actual installed state and the durable record provide reconciliation evidence; no continuous polling sequence is required by the interface.

Backdoor self-update or disablement can make its own tools unavailable. Durable lifecycle receipts support host replacement/caller settlement; an independent operator view is different evidence, not a substitute receipt.

## Full local Core API

On Public Core 2026.12.21 and later, an authorized Full Core API caller can save existing Mod auto-update consent via Core's Mod-management API. Read the running OpenAPI schema before selecting the route. This is not one of the dedicated Backdoor lifecycle tools, and saving consent does not refresh sources or start installation.

`burrow_api_request` invokes the same home-Core API router in-process, using trusted caller identity. It does not need browser authentication, a loopback URL, or the selected execution host. External HTTP authentication remains unchanged.

Example discovery request: `{"method":"GET","path":"/api/openapi.json"}`. OpenAPI describes routes; it is not an endpoint admission list.

Arguments are local `/api/...` `path` including encoded query, optional `method` (default `GET`), optional string/string-array `headers`, and at most one of `body`, `bodyText`, or `bodyBase64`. Absolute URLs and non-API targets are unsupported. All valid HTTP methods route normally, including writes. Archive Dream, Workflow Events, and Mod routes do not require named wrappers.

Results contain `{ok,status,headers,body,encoding,byteLength}`. Encoding is `json`, `utf8`, or `base64`; finite NDJSON is aggregate text, not a stream. Binary results include headers and byte counts. Route-specific pagination applies. HTTP 400/404/409 are response data; a 2xx acceptance does not establish asynchronous completion. Oversize responses fail explicitly rather than silently truncating.

Public Core 2026.12.31 requires the exact Task Board Execute route (`POST /api/task-board/tasks/<id>/execute`). Extra segments, a trailing slash or path navigation rejected by Core return 404; malformed IDs return 400 `task_id_invalid`. A valid missing ID returns HTTP 200 with `body.ok: false` and `task_not_found`; inspect the body, not only status. Admission with a running receipt is not completion. For Full Core API requests, task history’s `execution_started` records the authenticated calling agent and its session/run when present; details retain owning Mod, assigned worker, execution session and execution run. Use the worker receipt to inspect completion, not the initiator’s run.

From Public Core 2027.01.01, an authorized Core API PATCH of a visible Mod-managed scheduled job returns HTTP 403 with `body.ok: false` and `scheduled_job_mod_managed`. Do not retry through a different Core path or try to override its owner: only the owning Mod’s `context.scheduler.update` may edit, pause or resume it. Read, Run now and Delete retain their existing separate eligibility and authorization checks; unavailable-owner job routes return 404.

Unlike diagnostics, full API responses can include complete transcripts, exports, metadata, or credentials. Transport cancellation can leave an admitted route running. Existing route authority and operator scope still apply; this capability does not authorize changes to the caller's own grants or authentication.

Access-setting authentication varies by Core version: older versions require operator login even with authentication disabled; corrected versions allow the operator UI with authentication disabled and require login when enabled. API tokens do not authorize that access-setting route. Updating Backdoor alone does not change Core's route behavior.

### Correlated Mod operations

On compatible Core builds `burrow_mod_pending_operations` also returns `recent`, a bounded in-memory list of phase outcomes independent of the optional job reader. `diagnostics: unsupported` in inventory refers only to job queries. Group recent observations by `traceId` and compare `operationId`/`parentId`; hashed turn/input IDs correlate phases and are not raw API identifiers. For a chat issue distinguish host admission, provider, persistence and execution from browser submission, stream and render reports. Client observations are not trusted receipts. An empty history or missing browser event does not establish success or failure. The same trace may be available through configured OTel destinations; local history alone does not prove export.
