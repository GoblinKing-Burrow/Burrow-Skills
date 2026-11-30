---
name: burrow-auditor
version: 2026.11.30
description: "Auditor usage reference: project discovery, submission, result delivery, and recorded reports."
---

# Using Auditor

Auditor runs independent inspections through configured reviewers and stores original reports, verdicts, and comparisons. Availability does not require an audit. Verdicts are evidence, not Core approval requirements; this interface does not choose review, release, repair, or communication policy.

## Discovery and submission

Discover the installed Mod: Auditor catalog with `mcp_capabilities`. Its mod-authorized tools use the Mod's access rules rather than separate individual MCP grants. Live schemas describe supported fields and delivery modes.

- `auditor_projects` lists configured projects and runner eligibility.
- `auditor_submit` accepts `projectId`, `subject`, `objective`, optional `references`, and a stable `requestId`.
- `auditor_list` locates existing records.
- `auditor_read` retrieves a specific audit, original runner reports, and comparison when available.

The subject identifies what is being inspected; the objective identifies the question. References can identify full source commits, repository locations, release artifacts/source pins, interfaces, instance versions, or authorized access. Reviewers need access to the referenced subject. A source inspection does not establish live deployment behavior.

Submission idempotency requires the same request ID **and identical input**. A retry with changed input is not the same submission. A running job is not a completed report. Credentials and secrets are not suitable audit input or evidence.

## Result delivery options

The modes below describe delivery, not approval or required workflow:

- With `wake` unset or `false`, the response may include a passive `waitReceiptId`. If it reports `waitUnavailable`, `auditor_read` can still read the audit with `{ "id": "<audit ID>" }`. Optional native `mod_wait` can defer authorized work on the returned wait receipt, not the audit ID. A passive receipt does not require selecting a wait.
- `wake: true` requests report delivery through the supported wake mechanism.
- Manual Settings runs remain Archive-only.

If `mod_wait` is selected, its argument is the returned **wait receipt**, not the audit ID. That native call is made by itself and ends the current turn after accepted registration. Its checkpoint carries continuation context; it does not create review authority. Installed schemas determine which modes are available.

## Reports and verdicts

Reports are available in **Archive → Mods → Auditor** and through `auditor_read` with the audit ID. The recorded outcomes include **Pass**, **Fail**, **Inconclusive**, and **Split**. Original runner reports and a derived comparison are distinct records; a comparison failure does not erase available originals. Reports about different subjects are not equivalent inspections.

A **Fail** records findings or an unsuccessful inspection, not a mandatory repair/re-audit loop. A **Pass** does not prove uninspected behavior or later changes. Findings do not authorize implementation, publication, deployment, or changes to project settings. Acceptance requirements and any follow-up belong to the applicable operator/project instructions, not the verdict label. Auditor does not prescribe when to give progress updates or how to present the answer.
