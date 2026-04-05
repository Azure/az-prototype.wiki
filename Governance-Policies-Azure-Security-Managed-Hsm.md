# Managed Hsm
Governance policies for Managed Hsm

**Domain:** `azure-security`

### Patterns

| Name | Description |
| ---- | ----------- |
| Managed HSM with private endpoint and dual control | FIPS 140-2 Level 3 HSM with private access, soft delete, purge protection, and role separation |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy HSM with a single administrator | Specify at least 3 initialAdminObjectIds for quorum-based administration |
| Do not disable soft delete or purge protection | Always enable both with softDeleteRetentionInDays set to 90 |
| Do not combine Crypto Officer and Crypto User on the same identity | Use separate identities for key management (Officer) and key usage (User) |

### References

- [Azure Managed HSM documentation](https://learn.microsoft.com/azure/key-vault/managed-hsm/overview)
- [Managed HSM best practices](https://learn.microsoft.com/azure/key-vault/managed-hsm/best-practices)

<hr />

### Checks (5)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-HSM-001](#AZ-HSM-001)</span> | Required | Deploy Managed HSM with multiple administrators, RBAC authorization, and no public access |
| <span style="text-wrap:nowrap;">[AZ-HSM-002](#AZ-HSM-002)</span> | Required | Enable soft delete with 90-day retention and purge protection |
| <span style="text-wrap:nowrap;">[AZ-HSM-003](#AZ-HSM-003)</span> | Required | Download and securely store the security domain immediately after HSM activation |
| <span style="text-wrap:nowrap;">[AZ-HSM-004](#AZ-HSM-004)</span> | Required | Separate Crypto Officer and Crypto User roles — enforce dual control |
| <span style="text-wrap:nowrap;">[AZ-HSM-005](#AZ-HSM-005)</span> | Recommended | Enable diagnostic logging for all key operations to Log Analytics |

<hr />

## AZ-HSM-001
Deploy Managed HSM with multiple administrators, RBAC authorization, and no public access

**Severity:** Required  
**Rationale:** HSM protects the highest-value cryptographic keys; multiple admins prevent lockout, RBAC enables fine-grained control  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.KeyVault/managedHSMs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-hsm</span> | Private endpoint for Managed HSM to secure key operations |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.managedhsm.azure.net</span> | Private DNS zone for Managed HSM private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-hsm</span> | Diagnostic settings to route HSM audit logs to Log Analytics for compliance |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Managed HSM Crypto User / Officer</span> | RBAC local role assignments for key operations — separate Crypto User from Crypto Officer |

<hr />

## AZ-HSM-002
Enable soft delete with 90-day retention and purge protection

**Severity:** Required  
**Rationale:** HSM keys are irrecoverable if permanently deleted; purge protection prevents malicious or accidental permanent deletion  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.KeyVault/managedHSMs

<hr />

## AZ-HSM-003
Download and securely store the security domain immediately after HSM activation

**Severity:** Required  
**Rationale:** The security domain is required for disaster recovery; without it, the HSM and its keys are permanently lost  
**Agents:** `cloud-architect, security-reviewer`

### Targets

- Microsoft.KeyVault/managedHSMs

<hr />

## AZ-HSM-004
Separate Crypto Officer and Crypto User roles — enforce dual control

**Severity:** Required  
**Rationale:** Dual control prevents any single identity from both creating and using keys, reducing insider threat risk  
**Agents:** `cloud-architect, security-reviewer`

### Targets

- Microsoft.KeyVault/managedHSMs

<hr />

## AZ-HSM-005
Enable diagnostic logging for all key operations to Log Analytics

**Severity:** Recommended  
**Rationale:** HSM audit logs provide compliance evidence and anomaly detection for cryptographic operations  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer, monitoring-agent`

### Targets

- Microsoft.KeyVault/managedHSMs

<hr />
