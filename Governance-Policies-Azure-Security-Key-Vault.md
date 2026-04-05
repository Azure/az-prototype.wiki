# Key Vault
Governance policies for Key Vault

**Domain:** `azure-security`

### Patterns

| Name | Description |
| ---- | ----------- |
| Key Vault with RBAC and private endpoint | Complete Key Vault deployment with RBAC authorization, soft-delete, purge protection, private endpoint, diagnostics, and role assignments |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use access policies for authorization | Set enableRbacAuthorization = true and use role assignments |
| Do not disable soft-delete or purge protection | Keep both enabled with at least 90-day retention |
| Do not use service principal secrets to access Key Vault | Use managed identity with Key Vault RBAC roles |

### References

- [Key Vault best practices](https://learn.microsoft.com/azure/key-vault/general/best-practices)
- [Key Vault RBAC](https://learn.microsoft.com/azure/key-vault/general/rbac-guide)
- [Key Vault private endpoints](https://learn.microsoft.com/azure/key-vault/general/private-link-service)

<hr />

### Checks (2)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-KV-001](#AZ-KV-001)</span> | Required | Create Key Vault with RBAC authorization, soft-delete, purge protection, and public access disabled |
| <span style="text-wrap:nowrap;">[AZ-KV-002](#AZ-KV-002)</span> | Required | Assign Key Vault RBAC roles to application identities |

<hr />

## AZ-KV-001
Create Key Vault with RBAC authorization, soft-delete, purge protection, and public access disabled

**Severity:** Required  
**Rationale:** RBAC is the recommended authorization model; soft-delete and purge protection prevent accidental permanent deletion; private access only  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.KeyVault/vaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-keyvault</span> | Private endpoint for Key Vault — required when publicNetworkAccess is Disabled |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.vaultcore.azure.net</span> | Private DNS zone for Key Vault private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-keyvault</span> | Diagnostic settings for Key Vault to Log Analytics — audit trail for secret access and key operations |

<hr />

## AZ-KV-002
Assign Key Vault RBAC roles to application identities

**Severity:** Required  
**Rationale:** Least-privilege access via built-in roles replaces broad access policies  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.KeyVault/vaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Key Vault Secrets User</span> | Key Vault Secrets User role (4633458b-17de-408a-b874-0445c86b69e6) for reading secrets |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Key Vault Crypto User</span> | Key Vault Crypto User role (12338af0-0e69-4776-bea7-57ae8d297424) for cryptographic operations — ONLY required when the architecture uses key encrypt/decrypt/wrap/unwrap operations |

<hr />
