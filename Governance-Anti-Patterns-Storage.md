# Storage
Storage account access and data exposure detection

**Domain:** `storage`

<hr />

### Checks (2)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#ANTI-STOR-001">ANTI-STOR-001</a></td><td>Storage account shared key access enabled — disable shared key and use Entra ID RBAC with managed identity.</td></tr>
<tr><td><a href="#ANTI-STOR-002">ANTI-STOR-002</a></td><td>Blob public access enabled — set allowBlobPublicAccess = false.</td></tr>
</tbody>
</table>

<hr />

## ANTI-STOR-001
Storage account shared key access enabled — disable shared key and use Entra ID RBAC with managed identity.

**Rationale:** Shared key authentication is a legacy pattern that bypasses Entra ID conditional access, PIM, and per-identity audit trails.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Storage/storageAccounts</li></ul></td><td><ul><li>'account-level keys'</li><li>'account_key_enabled'</li><li>'shared_key_access = true'</li></ul></td><td><ul><li>'shared_access_key_enabled = false'</li><li>'allowSharedKeyAccess = false'</li><li>'# Use Microsoft Entra RBAC with managed identity'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-STOR-002
Blob public access enabled — set allowBlobPublicAccess = false.

**Rationale:** Public blob access allows anonymous internet users to read container contents without any authentication.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Storage/storageAccounts</li></ul></td><td><ul><li>'allow_blob_public_access = true'</li><li>'public_access = "blob"'</li><li>'public_access = "container"'</li></ul></td><td><ul><li>'allow_blob_public_access = false'</li><li>'allowBlobPublicAccess = false'</li><li>'public_access = "none"'</li></ul></td></tr>
</tbody>
</table>

<hr />
