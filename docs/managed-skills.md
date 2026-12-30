# How managed skills work

Burrow's own operating guidance should be available without making you copy and maintain it by hand. Current Core provides the managed catalog below; the older adoption path is retained for compatibility.

## Historical runtime: 2026.10.19

The public runtime at the [verified revision](sources.md) automatically provisions `burrow-runtime`. On first adoption, it creates the bundled fallback as a global skill and connects the official public Git source with automatic sync enabled, using `0 */6 * * *` in the operator timezone.

This is not a requirement to import `burrow-runtime` manually. Look at what is already installed first. Existing operator-owned content with that ID is not silently converted; existing configured sources, including disabled schedules, are preserved. Adoption is recorded once, so removing the source deliberately is not silently undone on reboot.

Bundled and Git-managed instruction text is read-only in the operator editor. Availability and assignments are separate controls. The [optional source-management guide](updates.md) describes this public runtime's library controls.

## Current implementation: Core and mod-managed skills

The dedicated managed catalog is implemented in current Core; the [Public 2026.12.28 source](https://github.com/GoblinKing-Burrow/Burrow/blob/v2026.12.28/backend/src/managed-skills.mjs) was rechecked on **28 December 2026**. It is absent from the historical runtime revision above; verify installed capabilities rather than interpreting that older snapshot as the current release. See [source pins](sources.md).

- Core declares `burrow-runtime`.
- Loaded Goblin Secret Store declares `goblin-secret-store`.
- Loaded Burrow Backdoor declares `burrow-backdoor`.
- Loaded Node Goblin declares `node-goblin-operations`.
- Loaded Menagerie declares `burrow-menagerie` for ordinary agents visiting their assigned resident, not for resident identity or operator instructions.
- Loaded Auditor declares `burrow-auditor` for project-based inspections. Its guidance describes tools and evidence, not operator acceptance policy.

The current Menagerie declaration uses the canonical `burrow-menagerie` ID and public repository path. The former ID was `menagerie-companion-visits`. The canonical instruction was verified in [Public 2026.12.28](https://github.com/GoblinKing-Burrow/Burrow-Skills/blob/v2026.12.28/burrow-menagerie/SKILL.md); that confirms upstream availability, not delivery to your installation. Let successful managed reconciliation follow the declaration rather than creating a manual duplicate or modifying managed files.

Burrow fetches these declarations from the official public skill repository and makes their managed copies available in agents' effective catalogs. You do not import and assign separate copies to activate this mechanism. A mod must actually load and declare the companion; merely having an old mod checkout does not establish that support.

### Automatic refresh

Burrow reconciles the desired managed set at startup, after Mod lifecycle changes, and periodically. The default refresh interval is six hours. With Public 2026.12.17 and compatible Development, matching official floating declarations use the validated packaged copy at startup and refresh from the installed channel's main branch independently of Core updates; Public follows Public main, not Development. If refresh fails, retain a compatible last working copy, or use the matching packaged fallback when no compatible copy exists. Explicit Git pins and unrelated sources keep their configured source. Check the installed revision and content hash.

The six-hour interval is a process-local background producer, not the optional library's cron schedule. `BURROW_MANAGED_SKILL_SYNC_INTERVAL_MS` can change it, with a minimum of 60 seconds. Background schedulers must be enabled for periodic checks. No agent/model invocation is needed.

Managed copies live under `<workspaceRoot>/global/managed-skills/<id>/`. Each copy records its fetched revision, package content hash and last successful synchronization time in `.burrow-managed-skill.json`. An empty ordinary Skills library is compatible with all managed operating skills being available.

Public 2026.12.16 introduced owner-scoped staging and publication. All declarations for one owner (Core or one loaded Mod) are staged together before that owner's replacement; an ordinary fetch or staging failure retains that owner's last working set, while independent owners can publish successfully. Core IDs are reserved; conflicting non-Core ownership is reported, not silently resolved by one Mod replacing another's skill. A rollback failure may leave an owner unavailable; do not infer whole-system success from one owner's result. Inspect `managed_skill_owner_refresh_failed` / `managed_skill_owner_refresh_restored` for owner status and `managed_skill_sync_unavailable` / `managed_skill_sync_restored` for aggregate producer health. These events are separate from Mod-source refresh or ordinary library synchronization.

A managed-skill synchronization failure after a successful mod transition is reported separately; it does not roll back that transition. Check the actual mod state and synchronization diagnostics independently. Mod activation/publication failures still fail the lifecycle operation. A stale companion instruction can remain until a successful reconciliation.

When a Mod is no longer loaded, successful reconciliation with a known Mod inventory removes its no-longer-declared managed copy independently of another owner's refresh failure. An unknown inventory preserves unclaimed copies. This does not delete a separately created operator skill.

### Managed means upstream-owned

Managed files are read-only. From Public 2026.12.16 onward, eligible operator-authored skills with the same ID take precedence: agent first, then global, then managed. A workspace file wins over Settings at the same scope. An explicit agent assignment counts as agent scope even when also global. Removing the override reveals the next available copy without changing the managed source.

These are ownership controls in Burrow, not a claim that a host administrator can never alter files. Keep custom procedures under distinct IDs rather than modifying runtime-managed copies.

### Available is not automatically loaded

Managed provisioning makes instructions discoverable. The agent still explicitly loads the relevant skill; neither provisioning nor assignment injects every complete skill into every prompt. The skill does not grant access to tools, credentials, or hosts.

## Versions and freshness

A Mods card can show three different versions: **Installed** is the mod package, **Running** is the active host, and **Managed skill** is the installed instruction's frontmatter `version`. None is a last-checked timestamp. An unchanged skill label alone does not prove unchanged text or a failed update.

Public 2026.12.29's published release includes six official skill snapshots, including `burrow-menagerie` and `burrow-auditor`; the [matching Skills tag](https://github.com/GoblinKing-Burrow/Burrow-Skills/tree/v2026.12.29) stamps all six with version `2026.12.29`. Development authoring can retain its own version labels. Separately, Projeckt MisManagement provides its bundled `burrow-pm` guide within `pm_project` (`operation: "guide"`); it is not one of those six managed Skills declarations. Published content and managed refresh remain distinct; older snapshots may retain earlier labels.

For read-only verification, inspect `GET /api/agents/<agentId>/skills` and its **`effectiveSkills`** entries, including `owner.scope: "managed"` and `owner.readOnly: true`. The ordinary assignment ID arrays alone do not describe managed availability. Compare the declared upstream revision with the installed metadata's `revision`, `version`, `contentHash` and `synchronizedAt`. The package hash covers paths, modes and bytes; it is different from the instruction-body hash recorded by `load_skill`.

There is no dedicated managed-skill **Sync now** operator route. Ordinary library sync, mod-source refresh, import and assignment control different mechanisms. Do not import duplicates or toggle/restart a working mod just to force a refresh; diagnose the managed producer and its next ordinary interval instead.

## Inspect before trusting

Review the [exact public instruction files](library.md) before enabling the integration that supplies them. Revisit changes when skills refresh. An instruction file can be stale or unsuitable for your setup even when it is readable and automatically maintained. Live tool schemas and your permission boundaries remain authoritative.

For your own instructions, continue to [optional text and Git skills](installation.md).


