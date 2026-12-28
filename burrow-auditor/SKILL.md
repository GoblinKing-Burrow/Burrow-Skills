---
name: burrow-auditor
version: 2026.12.28
description: "Auditor usage reference: project discovery, submission, result delivery, and recorded reports."
---

# Using Auditor

Auditor runs independent inspections through configured reviewers and stores original reports, verdicts, and comparisons. Availability does not require an audit. Verdicts are evidence, not Core approval requirements. Compatible Auditor versions return the operator-configured project policy separately; delivery mode does not choose it.

## Discovery and submission

Discover the installed Mod: Auditor catalog with `mcp_capabilities`. Its mod-authorized tools use the Mod's access rules rather than separate individual MCP grants. Live schemas describe supported fields and delivery modes.

- `auditor_projects` lists configured projects, their `auditMode` when supported, and runner eligibility.
- `auditor_submit` accepts `projectId`, `subject`, `objective`, optional `references` and `snapshot` when supported, and a stable `requestId`. Strict projects require the exact snapshot/reference being inspected.
- `auditor_list` locates existing caller-authorized records; optional `projectId`, `date`, `cursor`, and `limit` filter/page results. Follow `nextCursor` while `hasMore` even on an empty indexing page. If `inventoryIncomplete`, restart from the first page after storage recovers.
- `auditor_cancel({id})` requests cancellation of an owned audit. Read the resulting audit and any retained runner evidence; a cancellation request does not establish all underlying work stopped.
- `auditor_read` retrieves a specific audit, original runner reports, comparison and policy when available. In Auditor Public 2026.12.23 and compatible builds, optional `recorded: true` with the decoded audit ID reads the exact saved record without ordinary reconciliation or starting pending comparison work; ownership checks still apply. A `[mod:burrow-auditor:audit:<encodedId>]` is a locator, not proof of access or existence. Use `auditor_read({id, recorded: true})` to inspect the actual record. The Auditor pinned by Public Core 2026.12.22 does not expose this option.
- `auditor_decide`, when present in the live catalog, records an action (`correct`, `reaudit`, or `proceed`) and rationale for an owned final audit using `{id,requestId,action,rationale}`. It cannot authorize operator exceptions or change project settings.

The subject identifies what is being inspected; the objective identifies the question. References can identify full source commits, repository locations, release artifacts/source pins, interfaces, instance versions, or authorized access. Reviewers need access to the referenced subject. A source inspection does not establish live deployment behavior.

Auditor checks the submitted scope against configured project requirements and applicable contracts using technical evidence. Provide contract paths and exact inspection references, not conversation history. Auditor does not request private conversations. Missing chat history has no bearing on verdicts.

Submission idempotency requires the same request ID **and identical input**. A retry with changed input is not the same submission. A running job is not a completed report. Credentials and secrets are not suitable audit input or evidence.

## Result delivery options

The modes below describe delivery, not approval or required workflow:

- With `wake` unset or `false`, the response may include a passive `waitReceiptId`. If it reports `waitUnavailable`, `auditor_read` can still read the audit with `{ "id": "<audit ID>" }`. Optional native `mod_wait` can defer authorized work on the returned wait receipt, not the audit ID. A passive receipt does not require selecting a wait.
- `wake: true` requests report delivery through the supported wake mechanism.
- Manual Settings runs remain Archive-only.

If `mod_wait` is selected, its argument is the returned **wait receipt**, not the audit ID. That native call is made by itself and ends the current turn after accepted registration. Its checkpoint carries continuation context; it does not create review authority. Installed schemas determine which modes are available.

In Public Auditor 2026.12.11 and compatible Development builds, a new terminal completion above 64,000 UTF-8 JSON bytes carries only `auditId`, `readTool`, `status`, and `verdict`; use the audit ID for the full authorized detail. A pending notification indicates delivery is pending, not that the original audit needs to run again. Frozen delivery payloads are reused on retry.

## Reports and verdicts

Archive filter/cursor reads on compatible Auditor versions are live, not a frozen inventory. Incomplete inventory indicates unavailable records, not proof no audits exist. A cursor is not a grant. Auditor 2026.12.12 emits fixed-size scope bindings for continuation cursors. Preserve the original filters and caller; valid older cursors remain supported within the existing input limit.

Reports are available in **Archive → Mods → Auditor** and through `auditor_read` with the audit ID. The recorded outcomes include **Pass**, **Fail**, **Inconclusive**, and **Split**. Original runner reports and a derived comparison are distinct records; a comparison failure does not erase available originals. Reports about different subjects are not equivalent inspections.

In **Engineer** mode (the default), a **Fail** records findings or an unsuccessful inspection, not a mandatory repair/re-audit loop. The engineer decides whether to correct, re-audit, or proceed and records the rationale. A **Pass** does not prove uninspected behavior or later changes. Findings do not authorize implementation, publication, deployment, or changes to project settings. Acceptance requirements and any follow-up belong to the applicable operator/project instructions, not the verdict label. Auditor does not prescribe when to give progress updates or how to present the answer.


### Gemini report delivery

Auditor Public 2026.12.03 asks Gemini to return the complete original report and first-line verdict in the final response. Burrow Public 2026.12.03 separately preserves large reports that Gemini actually emits. In Auditor 2026.12.02, this specific report-delivery instruction was Development-only. A completed runner that leaves only a pointer does not establish that a report or valid verdict was delivered. The originals remain available in Archive or `auditor_read` when a comparison fails, if the individual reports were delivered. Updating does not rewrite earlier stored outcomes.

## Project policy on compatible Auditor versions

Settings → Auditor → Projects exposes **Audit policy: Engineer / Strict**. Existing projects default to Engineer. Each new audit freezes its project mode, scope and supplied snapshot; later settings changes affect new admissions, not the existing record. Historical audits without policy metadata do not acquire a retroactive policy.

`audit.policy` reports `{mode,state,mayProceed,reason}` separately from the recorded verdict and worker execution status. In Strict mode, submitted audited work remains pending while investigations/comparison run. A final PASS covers only the exact inspected snapshot and scope. FAIL, unresolved Split, Inconclusive, missing verdicts or unsuccessful inspections do not pass: correct the findings and submit the exact corrected snapshot for a subsequent PASS, or obtain an explicit operator exception. A narrow PASS on different work does not resolve the failed scope. Read the original reports; a continuation locator or boolean alone does not establish that remediation was inspected.

Operator Archive actions **Record decision** and **Record exception** retain their actor/reason and exact audit/snapshot. A recorded exception permits proceeding for that audit/snapshot without rewriting its original FAIL into PASS; it does not cover future changes. Ordinary Auditor tools cannot switch modes or grant exceptions. Existing trusted administrative access remains administrative access, not a new containment boundary.

Strict is an operator-selected requirement for work submitted to that project—not a requirement to audit every task, a Core tool restriction, or a universal release process. The live project/audit fields describe which policy actually applies. On older versions without these fields/tools, retain the applicable operator requirements rather than guessing a Strict gate or a PASS.
