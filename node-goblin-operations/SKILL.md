---
name: node-goblin-operations
version: 2026.12.31
description: "Node Goblin usage reference: controller endpoints, Linux and Windows hosts, pairing, execution, and diagnostics."
---

# Using Node Goblin

Node Goblin supplies remote execution endpoints to Burrow. Its controller Mod runs inside Burrow; the host gateway connects outbound to that controller. Core supplies generic execution routing. The host OS, connection, pairing, assignment, and operation results describe different boundaries, not a mandatory troubleshooting sequence.

## Controller address and host assignment

**Burrow → Node Goblin → Controller & TLS** contains the controller listener configuration. The endpoint is the **Burrow server's address and Node Goblin listener port**, not the Windows/Linux execution host's address and not the Burrow website URL. The default TLS port is **7443**; configured values can differ. A loopback bind is reachable only locally. Controller settings may require the indicated Burrow restart to apply.

Pairing compares the current code on the host with Burrow's pending request; local confirmation and controller approval establish trust for the intended gateway. Reconnects can replace a pending code. The existing Agent assignments screen supports multiple hosts per agent, each with an absolute workspace, and one default. Adding a host preserves the existing default; Make default changes it explicitly. Removing the current default while other hosts remain requires choosing another default first. Assignment changes apply to subsequent turns. Core lists assigned target IDs through `runtime_context_inspect`; optional `executionTarget` on native calls selects one assigned host for that operation without switching the saved default. An unassigned or unavailable selection fails rather than executing on another host.

A workspace is a working directory, **not a sandbox**. Execution uses the host account's OS permissions. Connection, approval, and assignment do not by themselves prove a command succeeded. A harmless command or file read can test execution when that is the question; it is not a required step for every diagnostic request.

## Linux/systemd host commands

On Ubuntu, released Mini 2026.12.02 can provision system-wide Node.js 24 through signed NodeSource APT when Node is missing or unsuitable and the operator consents. A working Node.js 24 is kept. A downloaded bootstrap run directly with sudo keeps the interactive prompt usable; piping straight into `sudo sh` may prevent input. `--install-node` explicitly authorizes unattended provisioning. Other distributions and staging still require a working Node.js 24 on PATH; local pairing confirmation requires Python 3. See the [released installation guide](https://github.com/GoblinKing-Burrow/Node-Goblin/blob/v2026.12.02/docs/installation.md#install-mini-node-goblin).


The Linux package runs as the configured `burrow` service account. Its operator CLI includes:

| Command | Meaning |
| --- | --- |
| `sudo node-goblin status` | Local service/connection information. |
| `sudo journalctl -u burrow-host-gateway.service -n 100 --no-pager` | Recent service logs; output can contain sensitive material. |
| `sudo node-goblin pairing-code` | Current pending pairing code. |
| `sudo node-goblin confirm-pairing CODE` | Local confirmation of that exact code. |
| `sudo node-goblin configure` | Saves connection configuration; does not restart an active daemon. |
| `sudo node-goblin connect` | Starts/enables the service; does not restart an already-active daemon. |
| `sudo node-goblin apply --restart` | Applies saved configuration by restarting the service. |

The selected Linux release's `sudo sh deploy/update.sh` replaces the installation and explicitly restarts the service. Running it through the very gateway it replaces can interrupt the caller; local execution or an independent SSH connection avoids that dependency. Ordinary installation followed by `connect` is not an equivalent restart. Restart/update can interrupt active work, and a dropped connection does not establish that an operation stopped or was rolled back.

Sensitive Linux locations include `/etc/burrow-host-gateway/gateway.env` and `/var/lib/burrow-host-gateway`. The supported uninstall preserves the account, configuration, identity/trust, and operation journal; it is not a credential purge.

## Optional Antigravity on a Linux gateway

Node Goblin Public 2026.12.05 and 2026.12.06 and compatible Development builds advertise official `agy` CLI availability to compatible Core releases. The Linux installer and updater accept the opt-in `--with-antigravity` flag. A separately installed official CLI needs to be visible to the gateway service account. The operator connects the Google account in Burrow’s Models settings, not on each gateway. This runner needs a trusted assigned Linux gateway; follow-ups stay on the admitted host and native session. CLI availability does not prove successful account authentication or inference. Use Burrow Public 2026.12.05 or compatible Development. Earlier Public Node Goblin builds through 2026.12.04 and Windows gateways do not offer this path.

## Windows x64 host

The per-user **Setup.exe** bundles Node.js 24 and the graphical setup/tray manager. It runs as the signed-in, non-elevated Windows account; no separate Node installation, PowerShell commands, or open terminal is needed for normal setup. The unsigned installer may produce a SmartScreen/unknown-publisher warning; a release checksum is not a publisher signature.

The GUI accepts the Burrow controller endpoint and Gateway ID, records local consent, displays the current pairing code, and provides local confirmation. Burrow supplies controller approval and agent assignment. Pairing grants shell/filesystem access as that Windows account, not a Linux `burrow` service account.

Closing the manager window leaves it in the notification area. **Stop gateway** stops the connection and its owned work; **Exit Node Goblin** also exits the manager. **Start Node Goblin on Windows sign-in** is optional user-session startup, not a machine-wide service or availability before sign-in. A newer Setup.exe updates the application; Windows Installed Apps uninstalls it while preserving configuration, pairing identity, and history.

Per-user directories are `%LOCALAPPDATA%\NodeGoblin\app`, `config`, and `state`. The old foreground PowerShell launcher remains a development/compatibility path, not the normal installer.

Windows shell operations accept `commandShell: "powershell"` or `"cmd"` where the supplied tool schema supports it. Omitted selection uses the platform default. Paths and permissions belong to Windows, not the controller or a Linux workspace.

### Optional desktop tool

The manager's **Enable desktop for this connection** is local opt-in. Desktop access starts off and is revoked on manager restart or controller disconnect. Its visible Stop control can revoke desktop access while shell/files access continues. Lock, UAC, secure desktops, elevation, and disconnected sessions can make the input desktop unavailable; shell success is not proof of interactive desktop access.

`node_goblin_desktop` also requires its separate agent grant. Actions include `status`, `screenshot` (primary-display JPEG), `windows`, `inspect`, and `invoke`, using the approved `targetId` and returned window/control IDs. Screenshots can expose anything visible on the primary display and return through the attachment route, not the operation journal. Interrupted invocations are not replayable; current application state is separate evidence of their effects. Desktop controls do not restrict a separately authorized shell process as that same account.

## Diagnostic evidence by boundary

Public Node Goblin 2026.12.12 and compatible Development gateways return the next byte offset at a UTF-8 character boundary. Continue with `nextOffsetBytes`; an offset inside a scalar, invalid encoding, or a budget too small for one character fails rather than returning corrupted text. A transport-truncated list, find or search is incomplete. A failed remote process result is distinct from dispatch not occurring; use the evidence returned for the selected operation.

These checks answer different questions and can be selected independently:

- Mod state: is the controller installed and loaded in the intended Burrow?
- Listener/reachability: is the configured address/port reachable from the host?
- Host process/logs: is the gateway running, and what error does it report?
- Trust: does the current identity/code correspond to the intended pending/approved host?
- Connection: is the host authenticated and connected?
- Assignment: does the intended agent target that host and working directory?
- Permissions: can its OS account access the requested path or process?
- Execution: what did an actual command or file operation return?

Backdoor can inspect the home Burrow while shell tools target a remote host; it is not a Node Goblin dependency. Neither service health nor an empty diagnostic result proves every other boundary is healthy. The interface requires no eight-layer inspection or fresh execution test for unrelated questions.

**Retained output (matching Public 2026.12.16 or compatible Development Core and Node Goblin):** A clipped preview is not an exit result. On the original assigned execution target, use the live `shell_exec` schema’s `outputRead` with the receipt’s operation ID, stream, and byte offset. Follow `nextOffsetBytes`. This reads existing redacted output only; it does not run the command or verify completion. An unknown outcome needs receipt reconciliation, not a new dispatch. Retention requires a negotiated scoped gateway request and can expire or become unavailable.

## Native minion transports

Compatible Node Goblin hosts provide private interactive transports for native Codex, Claude, and Gemini minions over the authenticated connection. These are not ordinary `process.exec` operations. Authentication material is carried by the private transport, not shell arguments or journals.

Linux installer/updater options `--with-codex`, `--with-claude`, and `--with-gemini` provision the corresponding CLI independently. A reported capability establishes executable discovery, not valid authentication, eligible models, or inference. Effective Burrow Minion settings and the spawn result describe enablement and eligibility. Missing remote transport fails rather than selecting another host silently. Core updates alone do not update an older gateway's transports.

Gemini requires an eligible direct Google API-key connection and exact enabled model, not OAuth, Vertex, or a pool. It is an explicit harness choice. Its saved native session is bound to host, target, connection, and model; no portable pool handoff is provided.

Matching Public Core/Node Goblin 2026.12.30 negotiate continuous-reader ownership on the single private open; absent negotiation uses the existing read mode. A lost or uncorrelated reply after dispatch leaves `spawned: null` / `launchStatus: "unknown"` rather than a proven rejection. No new open is sent to recover it. TERM acknowledgment does not prove exit or undo effects. Gemini receives the task at launch, so it may already have run; Codex, Claude and Antigravity only receive the task prompt after handoff. Check the original host and receipt before choosing replacement work.

Connection-owned interactive processes are terminated on disconnect. Their in-memory protocol is not recovered through the ordinary operation journal; ending a process does not undo already-applied workspace changes. A child result and workspace inspection can establish interrupted effects without assuming a replacement is required.
