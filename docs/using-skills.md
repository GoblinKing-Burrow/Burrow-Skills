# Assign and use optional skills

This page covers optional user-created or imported library skills. Core and mod-managed skills follow their own [automatic provisioning and ownership](managed-skills.md). Do not import duplicates to provision or update managed instructions. Public 2026.12.16 and later support deliberate operator-authored same-ID overrides; use distinct IDs for unrelated procedures.

Installing a skill adds it to the shared library. Assignment makes it available to an agent; loading brings its instructions into the agent's work.

## Assign the shared copy

1. Open **Settings → Skills → Installed skills**.
2. Select the skill. Search by name, ID, or description if needed; check the lifecycle and assignment filters if it is hidden.
3. In **Assignments**, select the agents that need it. Alternatively, enable **Assign globally** and click **Save skill** for every agent.

You can also open **Settings → Agents → [agent] → Skills** to change individual assignments. A global skill cannot be individually unchecked there. Remove its global assignment first if you want only selected agents to have it.

Assignments point to the same shared skill. They are not independent copies, so an upstream update or operator edit affects every agent assigned that ID.

## Understand lifecycle

- **available**: normal availability.
- **experimental**: available, with an experimental label.
- **deprecated**: available, with a deprecated label.
- **disabled**: unavailable for discovery/use through the effective skill catalog.

Experimental and deprecated do not disable a skill. To stop offering it, use disabled or remove the relevant assignment. Neither action revokes permissions previously granted to a mod, host, or credential.

## Ask for a small first use

After assigning your own skill (for example the `service-check` example in [authoring](authoring.md)), try a bounded request such as:

> List your available skills, load `service-check`, and explain its inspection steps without changing a service.

The agent can use `list_skills` to discover available entries and `load_skill` to read a selected ID. Assignment does not inject the full skill text into every prompt or guarantee use on a particular turn. The planner does not automatically select full skill bodies. An explicit operator project association is different: in the Task Board project editor, choose **Project skills** from the existing Settings library. Core resolves enabled associated skills by their exact Settings ID on each covered project turn, rather than allowing a same-ID workspace copy to substitute for the project instruction. This does not alter ordinary agent assignments, select a host, grant authority or make the project label itself an instruction.

For a real task, name the skill if you want to be explicit, state the desired result, and keep the task's authorization clear. Loading operating instructions is not evidence that the requested work succeeded; verify the actual operation separately.

## Skills, profiles, and memory

Use skills for reusable task procedures. Use agent profile documents for agent-specific behavior and orientation. Use Brains for explicit saved facts. None of those replaces live evidence when a service, repository, or permission may have changed.

## Advanced: a different skill with the same ID

On Public 2026.12.16 and later, available operator-authored skills resolve by ID in this order: agent, global, then managed, then other eligible library entries. Within each operator scope, workspace files win over Settings. A dual-assigned Settings entry counts as agent-specific for that agent. A Git import does not override a managed skill. Check the effective catalog for the source actually selected. Public 2026.12.13 used managed-first precedence. To intentionally customize a managed ID, create operator-owned text or a workspace skill with that exact ID and intended scope; verify the source for the selected agent. Unassigning or removing the override reveals the next eligible copy.

See [source coverage](sources.md) for the catalog and explicit-loading implementation.
