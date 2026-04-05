# Key Vault
Governance policies for Key Vault

**Domain:** `azure-security`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Key Vault with RBAC and private endpoint</td><td>Complete Key Vault deployment with RBAC authorization, soft-delete, purge protection, private endpoint, diagnostics, and role assignments</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use access policies for authorization</td><td>Set enableRbacAuthorization = true and use role assignments</td></tr>
<tr><td>Do not disable soft-delete or purge protection</td><td>Keep both enabled with at least 90-day retention</td></tr>
<tr><td>Do not use service principal secrets to access Key Vault</td><td>Use managed identity with Key Vault RBAC roles</td></tr>
</tbody>
</table>

### References

- [Key Vault best practices](https://learn.microsoft.com/azure/key-vault/general/best-practices)
- [Key Vault RBAC](https://learn.microsoft.com/azure/key-vault/general/rbac-guide)
- [Key Vault private endpoints](https://learn.microsoft.com/azure/key-vault/general/private-link-service)

<hr />

### Checks (2)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-KV-001">AZ-KV-001</a></td><td>Required</td><td>Create Key Vault with RBAC authorization, soft-delete, purge protection, and public access disabled</td></tr>
<tr><td><a href="#AZ-KV-002">AZ-KV-002</a></td><td>Required</td><td>Assign Key Vault RBAC roles to application identities</td></tr>
</tbody>
</table>

<hr />

## AZ-KV-001
Create Key Vault with RBAC authorization, soft-delete, purge protection, and public access disabled

**Severity:** Required  
**Rationale:** RBAC is the recommended authorization model; soft-delete and purge protection prevent accidental permanent deletion; private access only  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.KeyVault/vaults

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-keyvault</td><td>Private endpoint for Key Vault — required when publicNetworkAccess is Disabled</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.vaultcore.azure.net</td><td>Private DNS zone for Key Vault private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-keyvault</td><td>Diagnostic settings for Key Vault to Log Analytics — audit trail for secret access and key operations</td></tr>
</tbody>
</table>

<hr />

## AZ-KV-002
Assign Key Vault RBAC roles to application identities

**Severity:** Required  
**Rationale:** Least-privilege access via built-in roles replaces broad access policies  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.KeyVault/vaults

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Key Vault Secrets User</td><td>Key Vault Secrets User role (4633458b-17de-408a-b874-0445c86b69e6) for reading secrets</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Key Vault Crypto User</td><td>Key Vault Crypto User role (12338af0-0e69-4776-bea7-57ae8d297424) for cryptographic operations — ONLY required when the architecture uses key encrypt/decrypt/wrap/unwrap operations</td></tr>
</tbody>
</table>

<hr />
