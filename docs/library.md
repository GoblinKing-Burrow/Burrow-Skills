# Explore the public skill library

Read the public instruction files before trusting or using them. The runtime skill is provisioned automatically; current Core's managed system also supplies the loaded mods’ declared companions. See [managed skills and release coverage](managed-skills.md).

The public source is:

```text
https://github.com/GoblinKing-Burrow/Burrow-Skills.git
```

The links below open the current public instruction files. Review their Git history and your installed skill version when comparing changes; these live links can advance after this guide is written. These are source paths, not an instruction to import managed operating skills. Manual import applies only to older compatible runtimes lacking the automatic mechanism; check installed capabilities first.

| Skill | Source path | What it teaches |
| --- | --- | --- |
| Burrow runtime | [burrow-runtime/SKILL.md](https://github.com/GoblinKing-Burrow/Burrow-Skills/blob/main/burrow-runtime/SKILL.md) | Conversation, workspace context, tool discovery, memory, delegation, skills, and evidence-based verification |
| Goblin Secret Store | [goblin-secret-store/SKILL.md](https://github.com/GoblinKing-Burrow/Burrow-Skills/blob/main/goblin-secret-store/SKILL.md) | Discovering assigned credentials and using protected references without exposing values |
| Burrow Backdoor | [burrow-backdoor/SKILL.md](https://github.com/GoblinKing-Burrow/Burrow-Skills/blob/main/burrow-backdoor/SKILL.md) | Home-Burrow diagnostics, durable mod administration, and separately authorized full Core API requests |
| Node Goblin operations | [node-goblin-operations/SKILL.md](https://github.com/GoblinKing-Burrow/Burrow-Skills/blob/main/node-goblin-operations/SKILL.md) | Separating service health, pairing, connectivity, assignment, and verified remote execution |
| Menagerie companion visits | [burrow-menagerie/SKILL.md](https://github.com/GoblinKing-Burrow/Burrow-Skills/blob/main/burrow-menagerie/SKILL.md) | Native A2A visits, the visitor journal, assigned-parent inventory scope and avoiding duplicate gift records |
| Burrow Auditor | [burrow-auditor/SKILL.md](https://github.com/GoblinKing-Burrow/Burrow-Skills/blob/main/burrow-auditor/SKILL.md) | Finding saved audit projects, submitting inspections and reading advisory results and evidence |

On Core builds with the compact runtime trust contract, the full runtime skill is a usage reference loaded when needed, not the permanent ordinary-chat prompt. Its presence does not grant tools or permission.

### Menagerie companion visits

The public companion instruction, `burrow-menagerie/SKILL.md`, is declared by loaded Menagerie for ordinary agents visiting their assigned resident. It does not supply resident identity or operator instructions. The canonical [Public 2026.12.28 instruction](https://github.com/GoblinKing-Burrow/Burrow-Skills/blob/v2026.12.28/burrow-menagerie/SKILL.md) is present; source availability does not establish a particular installation's refresh. Check installed managed metadata.

The canonical ID is now `burrow-menagerie`; `menagerie-companion-visits` is the former ID. Do not manually import a duplicate or rename installed managed files. A successful managed reconciliation follows the current declaration and removes no-longer-declared managed copies.

Starting in Public Menagerie and Core 2026.12.07, assigned-resident visits use a persistent `Menagerie - <Agent>` group room. Public Menagerie 2026.12.25 schedules invitations directly in that room (compatible Core 2026.12.12 or later, preferably matching Public 2026.12.25). The owner can send one targeted `group_chats_send` to eligible assigned residents, and their independent responses appear in the running transcript. Admission is not contact; read the recent private visitor journal before contact and store a factual recap afterward as specified by the visit feature. Earlier private sessions remain historical. A visit is not permission to schedule additional activity.

Independent or otherwise separate direct conversations continue to use native A2A. The visitor journal remains separate from resident notebooks, shared interactions and Brains. It also supports standalone reads and writes; conversation presentation and activities remain matters for the operator/profile.

The saved assigned parent can target their resident's inventory with `agentId`; this does not grant another resident's inventory, notebook or Dream access. Discover the current schema and preserve concurrency tokens and provenance. For accepted **untracked** gifts, the recipient alone adds the holding then records supplied acquisition provenance. Tracked gifts use the existing `itemId` through exchange, without a second recipient copy. No gift or inventory entry is required merely to visit. See the [source receipt](sources.md).

## Start with the integration you actually use

For GSS, review its credential-handling instructions and configure the mod and record access. For Node Goblin, the operations skill maps diagnostics to the relevant layer; making it available does not pair or approve a host. In the current managed system, these companions come from loaded mods automatically.

The historical 2026.10.19 runtime already provisions `burrow-runtime` and adopts its automatic official Git source by default. That historical library-source setup is not the current managed catalog. On current Core, inspect the managed metadata and effective catalog; connecting a legacy library source does not update the authoritative managed copy.

## Native peer messaging is separate from diagnostics

Use native `agent_send_message` directly for a known canonical agent ID or unique full display name, including spaces. Exact IDs take precedence; unknown or ambiguous names fail without sending. If discovery or disambiguation is necessary and your runtime exposes `agents_list`, use that native directory rather than loading Backdoor or inspecting health/sessions. The directory lists IDs, names and enabled state, not access to peer data. On runtimes with mod-owned agents, those peers appear only when they support A2A and their owning provider is live. Direct sends recheck both mod-owned participants, so a known ID cannot bypass provider unavailability or disabled A2A. It supports optional `query`, `includeDisabled`, `limit` and `cursor`; follow `nextCursor` with unchanged filters. Narrow the query or limit if the provider budget omits cards.

In an actual group room, native A2A between current members posts the addressed message and reply to the room, and the recipient receives the shared transcript. Omit `targetSessionId`; private inbox settings do not control room delivery. Verify the room audience before sharing information. Mentioning a room or naming a peer does not create room authority.

The addressed member's final reply appears under their name. Once a successful published reply resolves the request, the initiating operator room turn can use `finish_group_reply` when offered to end without posting another message. A substantive follow-up is still possible. This control does not replace the final response in private exchanges or nested recipient runs.

Private incoming A2A respects the receiving agent's inbox preference. With `a2aInDefault: false`, default-session routes, including an explicit `targetSessionId: "default"` and mirrored final replies, use that receiver's per-sender inbox. Explicit nondefault targets remain addressable. Check the routing receipt rather than assuming delivery to the operator's current chat. Inspect reply `ok`, `decision` and error fields; failed or partial answers are not completion, and a blocked reply reports a boundary.

For an active incoming private `request_reply` or `request_reply_complete` exchange, your final response is automatically delivered to the attributed sending agent. Answer as yourself and do not send the same answer separately with `agent_send_message`. Distinct progress updates, deliberate follow-up questions and other-peer messages remain available; historical peer content does not activate these reply mechanics.

For `agent_message_reply_cycle`, return your result as the final reply in the existing exchange rather than requesting a reciprocal reply from the waiting session. Runtime-owned minion depth also limits nested spawning; do not use a reopened child or invented lineage arguments to bypass a leaf.

Ordinary A2A does not require a Backdoor skill/provider or an MCP catalog lookup. On older runtimes without native discovery, use a known accepted recipient or an available directory only when needed. Follow the installed tool schemas: updated skill instructions do not add tools to older runtimes.

## Resolve a Task Board project

Selecting a chat project supplies its current description, notes and annotated paths under **Conversation active project**. Task Board Execute and scheduled task runs instead carry the task's own project context without changing the chat selection. `tasks_list` returns task records with `projectId`, not the project's notes or paths.

For an unselected project, use the native read-only `projects_read({projectId})` on current Public Core, with the exact ID or unambiguous exact name; `projects_list` locates projects if needed. These tools return the description, notes and annotated paths without changing the selected project. On older builds without native project tools, authorized Backdoor full Core API access can request `{"method":"GET","path":"/api/task-board/projects"}` and match `body.projects`. Project context does not select a host, authorize changes, set a working directory or prove a path exists. Verify the path on the selected host. Native task-backed schedules use `jobKind: "task"` and public argument `taskId`.

## Use a protected credential in a command

The GSS skill includes a concrete `gss_use` → `shell_exec` example: obtain the protected reference for an assigned record's token, then supply that actual returned reference through `protectedBindings`, for example `{"GH_TOKEN":"protected://<returned-reference>"}`, while running the authorized `gh api` command. The placeholder is not a usable credential. Do not print the token, place it in command arguments or persist a CLI login merely to use it. Follow the current tool schema, record assignment and selected-host support; the example does not grant broader credential access.

## Native coding minions

Current Public `spawn_subagent` supports Burrow, Codex, Claude, explicitly requested Gemini and (since 2026.12.05) the separate Antigravity native harness. Effective global settings apply unless an agent override is enabled; native enable flags are independent of the default harness. Gemini is not a default-harness choice. Codex and Claude use their own eligible OAuth connection/model or supported provider pool; Gemini uses an enabled direct Google Generative Language API-key connection and exact enabled model, not OAuth, Vertex or pools. Each native harness also needs its executable and matching transport on the selected host. Burrow uses its effective `burrowModel`, or inherits the actual parent turn model when that pair is null. From Public 2026.12.05 Antigravity requires an eligible named Google Antigravity connection, exact enabled CLI model slug, and supported host CLI transport. This connection remains ineligible for generic Burrow Minions and Forge. Public 2026.12.27 adds explicit regular-agent Antigravity chat via the official ACP runner, but its model cannot be implicitly inherited by a generic Burrow Minion. Configure a separate eligible direct model for that.

Where **Lock model** is available, an unlocked configured pair is a fallback: an explicit eligible model may be selected on that same connection/pool without changing settings. A locked mismatch fails with `*_model_locked`; an unavailable model does not silently fall back. Older releases can still reject overrides as unsupported. Gemini follow-ups retain their saved native session, host, filesystem target, connection and exact model; they do not use portable pool handoff. A running or unreconciled session must be reconciled before retrying. Native coding approval mode is not an OS sandbox, and inspect-only policy or unsupported hard boundaries can reject dispatch.

Normal dispatch needs no profile picker or profile-read prerequisite. Retained compatibility profiles apply only when explicitly requested through a supported legacy field. Native final text and activity labels do not prove file changes or verification; inspect the result and workspace. Missing capability, model, policy or transport fails instead of silently moving work to another host. The runtime and Node Goblin instruction updates describe this boundary without changing executable behavior or operator settings.

## Recall and shared mod guidance

The runtime skill distinguishes explicit `session_search` evidence from current instructions. Returned `sourceId` and `sourceSessionId` identify the original entry and session for exact expansion. `session_recall_not_ready` means indexing is unfinished, not that history is empty; exact expansion can remain available while neighbor windows are unavailable. Optional semantic ranking can fall back to lexical hits if its provider is unavailable.

Enabled, available mods can supply separately attributed current-turn shared guidance. This does not replace an agent profile or grant tools. Current replay excludes runtime-marked prior turn-support snapshots and supplies fresh support once, while retaining original dispatch evidence. Model-facing profile and context sections use readable record headings; original names and `mod://` provenance remain in receipts, not editable local files. Check installed runtime capabilities; publishing new skill text does not add these implementation features to older releases.

## Saved photos in Forge

The runtime skill now explains saved-photo discovery and selection for supported image or video generation: your own photo, selected registered agents and the operator photo. Inspect `forge_catalog` and the installed `forge_create_job` schema before using `useAgentReferenceImage`, `referenceAgentIds` or `useOperatorReferenceImage`; older runtimes may expose only the own-photo flag. Uploading a photo does not start generation or authorize it. Unsupported models and missing photos fail without silently reverting to text-only generation.


In current Core, native `forge_create_job` waits for completion and automatically delivers succeeded artifacts as agent messages in the current chat. A successful response does not require another `forge_attach_artifact` call. Older installed schemas may instead return a queued job that requires inspection and attachment. After an interrupted wait, inspect the existing job and its separate delivery status before retrying: generation can continue after the waiter disconnects, and `forge_delivery_failed` does not mean the paid generation failed. Do not generate a second image merely to repair delivery.
### GIF, video references and repeat delivery

Current `forge_catalog` advertises model-specific `imageOptions`, including supported output formats, sizes and GIF controls. `forge_create_job` accepts typed image settings only for compatible image models; do not infer GIF support from a model name. GIF defaults are nine frames at 200 ms and auto size. Explicit frame count is 2–16, duration 20–2000 ms rounded to 10 ms, with advertised dimension limits.

Supported image and video models accept saved portraits and ordered prior Forge image references. Discover the model’s `referenceArtifacts` support, then pass `{jobId, artifactId}` pairs from existing Forge records. Saved portraits come first, followed by these artifacts. Video reference limits are model/workflow-specific; check `forge_catalog` instead of assuming a fixed count. Public 2026.12.18 added combined reference boards for image jobs with multiple agents, so each selected agent's default sheets count as one provider input board in that case; otherwise each sheet counts separately. Artifact inputs must be succeeded PNG/JPEG/WebP images up to 20 MiB each; GIF and private mod artifacts are excluded. Missing or invalid sources fail without generation or fallback. For a runtime-owned PNG/JPEG/WebP already visible in the current chat, discover `referenceAttachments` support and pass its attachment ID in `referenceAttachmentIds`; these inputs follow artifact references. This is image-editing source selection, not an assumption that every upload is a character portrait. Arbitrary image bytes, URLs and filesystem paths remain unsupported.

Explicit `forge_attach_artifact` is idempotent within one assistant turn. A later authorized turn can resend an existing artifact without regenerating it. Automatic successful generation already delivers its attachments; do not attach them again merely because they appear in the result.

### Reopen an existing Forge image across chats

Current Core also accepts `[forge:JOB_ID:ARTIFACT_ID]` (or the same literal without brackets) as `attachment_view`'s `attachmentId`. Obtain both UUIDs from the existing job/artifact record. This operator-scoped, read-only lookup opens the original PNG/JPEG/GIF/WebP in another chat without generation or copying it into that chat. Missing/deleted artifacts, unsupported media and images over 20 MiB fail explicitly. Older runtimes may lack this reference format.

### Parked board tasks

Current native task tools accept `status: "parked"`. Parked tasks remain retrievable but cannot execute or be scheduled until moved out of Parked. The runtime instructions distinguish that holding state from active work; a tool being available is not authorization to resume it.

## Check compatibility before assignment

The Backdoor skill covers the current system mod’s diagnostics, durable mod-administration tools and full local Core API requests, with compatibility guidance for older deployments. Administrative access is separate from global diagnostics. Mod management requires `mod-management-v1` and membership in `modManagementAgentIds`; full API requires its independent `core-api-v1` grant and membership in `coreApiAgentIds`. The two agent assignments are independent, so management approval or assignment alone does not authorize API access. Full API responses are not sanitized diagnostic projections, and generic API requests do not inherit durable lifecycle receipts. Follow the [current Backdoor guide](https://docs.goblin-kingdom.com/burrow-backdoor/) for setup and discover your installed tool schemas before acting. A queued lifecycle receipt is not a completed installation or update. Optional install/update `version` must match the inspected source's latest version; it is a guard against a changed source, not a historical-release selector.

### Inspect a saved provider request

Where supported, discover `burrow_get_provider_requests` and list a run using `runId` plus applicable `agentId`/`sessionId` scope. The list returns physical request IDs in recorded order, continuation metadata and capture states, not request bodies. Add the selected `requestId` to inspect its redacted body. A physical request ID is not a logical model-call number. Operator access is also available through Archive → Proof → Redacted provider requests.

This uses existing caller-scoped diagnostics, not the separate full Core API grant. Bodies are retained for up to three days, and earlier removal of the whole trace can remove them sooner. Distinguish `available`, `expired`, `not_captured` and `unavailable`; a missing run, scope denial or unsupported feature is not evidence of expiration. Inspect the relevant redacted `request.body` rather than inferring what was sent from the visible conversation alone.

Likewise, a tool name in any skill is not proof that your installed version exposes it. Review instructions alongside the version of the application or mod you run. Skills can change independently of those applications.

[Add an optional skill](installation.md) · [Source revisions](sources.md)




## Paged Plug-Ins action discovery (Public 2026.12.29)

The runtime tool contract in [Plug-Ins Public 2026.12.29](https://github.com/GoblinKing-Burrow/Burrow-Plug/tree/v2026.12.29) provides paged granted action summaries via `plug_actions`, exact input schema lookup by account and action IDs, and chunked large action details. Follow `nextCursor` with unchanged arguments and restart discovery on stale cursor. Use `plug_result` for already-received direct-connector result pages, never an additional `plug_call` to recover an uncertain result. Discover current tools and grants; this guidance does not install the Mod or expand an agent's authority. See [the Plug-Ins reference](https://docs.goblin-kingdom.com/burrow-plug-ins/reference/#discovery-and-direct-inventory).
