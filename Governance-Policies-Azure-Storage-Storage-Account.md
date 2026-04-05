# Storage Account
Governance policies for Storage Account

**Domain:** `azure-storage`

### Patterns

| Name | Description |
| ---- | ----------- |
| Storage account with security baseline | Complete storage deployment with RBAC, private endpoint, blob versioning, diagnostics, and role assignment |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use shared key or account key for application access | Use managed identity with Storage Blob Data Contributor role |
| Do not enable public blob access for internal data | Disable public access and use private endpoints with managed identity |
| Do not use SAS tokens for long-lived access | Use managed identity RBAC for application access; use user delegation SAS only for short-lived anonymous access |

### References

- [Storage security recommendations](https://learn.microsoft.com/azure/storage/blobs/security-recommendations)
- [Storage account overview](https://learn.microsoft.com/azure/storage/common/storage-account-overview)
- [Storage private endpoints](https://learn.microsoft.com/azure/storage/common/storage-private-endpoints)
- [WAF: Azure Blob Storage service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-blob-storage)
- [Blob data protection overview](https://learn.microsoft.com/azure/storage/blobs/data-protection-overview)
- [Immutable storage for blobs](https://learn.microsoft.com/azure/storage/blobs/immutable-storage-overview)

<hr />

### Checks (8)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-ST-001](#AZ-ST-001)</span> | Required | Create Storage Account with shared key disabled, public blob access disabled, TLS 1.2, HTTPS-only, and public network access disabled |
| <span style="text-wrap:nowrap;">[AZ-ST-002](#AZ-ST-002)</span> | Recommended | Enable blob versioning and soft delete for data protection |
| <span style="text-wrap:nowrap;">[AZ-ST-003](#AZ-ST-003)</span> | Recommended | Enable diagnostic settings to Log Analytics workspace |
| <span style="text-wrap:nowrap;">[AZ-ST-004](#AZ-ST-004)</span> | Recommended | Configure lifecycle management policies for cost optimization |
| <span style="text-wrap:nowrap;">[AZ-ST-005](#AZ-ST-005)</span> | Recommended | Configure zone-redundant or geo-zone-redundant storage replication |
| <span style="text-wrap:nowrap;">[AZ-ST-006](#AZ-ST-006)</span> | Recommended | Enable point-in-time restore for block blob data protection |
| <span style="text-wrap:nowrap;">[AZ-ST-007](#AZ-ST-007)</span> | Recommended | Apply an Azure Resource Manager lock on the storage account |
| <span style="text-wrap:nowrap;">[AZ-ST-008](#AZ-ST-008)</span> | Recommended | Enable immutability policies for compliance-critical blob data |

<hr />

## AZ-ST-001
Create Storage Account with shared key disabled, public blob access disabled, TLS 1.2, HTTPS-only, and public network access disabled

**Severity:** Required  
**Rationale:** Shared keys grant full account access and cannot be scoped; public blob access risks data exposure; TLS 1.2 is the minimum secure transport  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Storage/storageAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-storage-blob</span> | Private endpoint for blob storage — required when publicNetworkAccess is Disabled |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.blob.core.windows.net</span> | Private DNS zone for blob storage private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Storage Blob Data Contributor</span> | Storage Blob Data Contributor role (ba92f5b4-2d11-453d-a403-e96b0029c9fe) for application identity |

<hr />

## AZ-ST-002
Enable blob versioning and soft delete for data protection

**Severity:** Recommended  
**Rationale:** Allows recovery from accidental deletion or overwrites  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Storage/storageAccounts

<hr />

## AZ-ST-003
Enable diagnostic settings to Log Analytics workspace

**Severity:** Recommended  
**Rationale:** Audit trail for storage access and performance monitoring  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Storage/storageAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-storage</span> | Diagnostic settings for blob storage to Log Analytics |

<hr />

## AZ-ST-004
Configure lifecycle management policies for cost optimization

**Severity:** Recommended  
**Rationale:** Automatically tier or delete blobs based on age and access patterns  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, cost-analyst`

### Targets

- Microsoft.Storage/storageAccounts

<hr />

## AZ-ST-005
Configure zone-redundant or geo-zone-redundant storage replication

**Severity:** Recommended  
**Rationale:** WAF Reliability: ZRS replicates across availability zones; GZRS adds cross-region protection for maximum durability and availability during outages  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Storage/storageAccounts

<hr />

## AZ-ST-006
Enable point-in-time restore for block blob data protection

**Severity:** Recommended  
**Rationale:** WAF Reliability: Point-in-time restore protects against accidental blob deletion or corruption, allowing restoration of block blob data to an earlier state  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Storage/storageAccounts

<hr />

## AZ-ST-007
Apply an Azure Resource Manager lock on the storage account

**Severity:** Recommended  
**Rationale:** WAF Security: Locking the account prevents accidental deletion and resulting data loss  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Storage/storageAccounts

<hr />

## AZ-ST-008
Enable immutability policies for compliance-critical blob data

**Severity:** Recommended  
**Rationale:** WAF Security: Immutability policies protect blobs stored for legal, compliance, or other business purposes from being modified or deleted  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, security-reviewer`

### Targets

- Microsoft.Storage/storageAccounts

<hr />
