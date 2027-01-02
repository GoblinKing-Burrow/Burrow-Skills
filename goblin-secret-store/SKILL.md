---
name: goblin-secret-store
version: 2027.01.02
description: "Secret Store usage reference: assigned credential discovery, protected bindings, and access semantics."
---

# Using Goblin Secret Store

Goblin Secret Store (GSS) protects stored credentials and returns managed references rather than plaintext. The live provider, trusted caller, record ACL, and current record version determine access. This skill grants none of those permissions.

## Agent tools

Discover the installed provider and live schemas through MCP:

- `gss_list {}` returns assigned records and public metadata.
- `gss_read {id}` returns additional authorized metadata/public fields.
- `gss_use {id, field}` returns a protected reference for an authorized field.

These are independent operations, not a required three-call sequence when the needed record and field are already known. Agent tools do not administer records, sharing, or ACLs. Tools are mod-authorized: GSS assignment supplies the access check without a separate individual MCP grant. An `id` selects a record, not a caller identity.

## Protected bindings

Matching Public Core and GSS 2026.12.12 introduce paged reference discovery for Core's secret-reference catalog. This is separate from the ordinary `gss_list` agent tool, which still takes `{}` and has no cursor argument. A successful empty first page, an incomplete discovery, and a denied request have different meanings. Metadata listing does not reveal a protected value or establish access at use time.

A returned `protected://` reference is usable only through a compatible tool's protected-binding field. For example, after obtaining the intended GitHub token:

```json
{
  "command": "gh api repos/OWNER/REPO --jq .full_name",
  "protectedBindings": {"GH_TOKEN": "protected://<returned-reference>"}
}
```

`OWNER/REPO` and the reference are placeholders. The actual reference comes from the tool result; Burrow injects its value into that process as `GH_TOKEN`. Secrets and references do not belong in command text, source, logs, chat, memory, documentation, or unsupported tool arguments. Echoing environment values, debug dumps, and rendered configuration can expose injected secrets.

Bindings protect normal model-visible output and command text; they do not sandbox the receiving process or conceal the value from its destination. Public record fields and names are discovery metadata, not protected storage.

## Access and operator administration

References are caller-, session-, conversation-, record-version-, and field-bound. Expiry, edits, restore, ACL changes, provider disablement, or restart can invalidate them. Consumption rechecks authorization; an earlier issuance is not permanent access.

**Operator action:** access is revoked through the record ACL or by disabling the provider. Removing an unrelated MCP grant is not GSS revocation. These are administrative controls, not instructions for an agent to change permissions. A denial is not authorization to obtain the same secret through another route.

In Public GSS 2026.12.11 and compatible Development, an unreadable record quarantined during deleted-agent cleanup is unavailable to agent tools and already-issued references. Other records may still work. A missing record in agent discovery does not distinguish quarantine from missing assignment; only authenticated vault management can inspect quarantine. A denied reference does not authorize looking for plaintext elsewhere.

## Result meanings

- Provider absent/disabled means GSS is unavailable, not that the credential does not exist.
- Record not listed/access denied indicates the caller lacks that access, not that another caller has none.
- Expired/revoked reference means that reference cannot currently be consumed. Fresh issuance remains subject to current authorization.
- A destination without protected-binding support cannot consume the reference through ordinary arguments; the reference is not a way to resolve plaintext manually.

Returned diagnostics establish the failed boundary, not successful authentication to the destination service. A credential being assigned also does not authorize unrelated operations.
