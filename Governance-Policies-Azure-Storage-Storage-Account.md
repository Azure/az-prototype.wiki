# Storage Account
Governance policies for Storage Account

**Domain:** `azure-storage`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Storage account with security baseline</td><td>Complete storage deployment with RBAC, private endpoint, blob versioning, diagnostics, and role assignment</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use shared key or account key for application access</td><td>Use managed identity with Storage Blob Data Contributor role</td></tr>
<tr><td>Do not enable public blob access for internal data</td><td>Disable public access and use private endpoints with managed identity</td></tr>
<tr><td>Do not use SAS tokens for long-lived access</td><td>Use managed identity RBAC for application access; use user delegation SAS only for short-lived anonymous access</td></tr>
</tbody>
</table>

### References

- [Storage security recommendations](https://learn.microsoft.com/azure/storage/blobs/security-recommendations)
- [Storage account overview](https://learn.microsoft.com/azure/storage/common/storage-account-overview)
- [Storage private endpoints](https://learn.microsoft.com/azure/storage/common/storage-private-endpoints)
- [WAF: Azure Blob Storage service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-blob-storage)
- [Blob data protection overview](https://learn.microsoft.com/azure/storage/blobs/data-protection-overview)
- [Immutable storage for blobs](https://learn.microsoft.com/azure/storage/blobs/immutable-storage-overview)

<hr />

### Checks (8)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-ST-001">AZ-ST-001</a></td><td>Required</td><td>Create Storage Account with shared key disabled, public blob access disabled, TLS 1.2, HTTPS-only, and public network access disabled</td></tr>
<tr><td><a href="#AZ-ST-002">AZ-ST-002</a></td><td>Recommended</td><td>Enable blob versioning and soft delete for data protection</td></tr>
<tr><td><a href="#AZ-ST-003">AZ-ST-003</a></td><td>Recommended</td><td>Enable diagnostic settings to Log Analytics workspace</td></tr>
<tr><td><a href="#AZ-ST-004">AZ-ST-004</a></td><td>Recommended</td><td>Configure lifecycle management policies for cost optimization</td></tr>
<tr><td><a href="#AZ-ST-005">AZ-ST-005</a></td><td>Recommended</td><td>Configure zone-redundant or geo-zone-redundant storage replication</td></tr>
<tr><td><a href="#AZ-ST-006">AZ-ST-006</a></td><td>Recommended</td><td>Enable point-in-time restore for block blob data protection</td></tr>
<tr><td><a href="#AZ-ST-007">AZ-ST-007</a></td><td>Recommended</td><td>Apply an Azure Resource Manager lock on the storage account</td></tr>
<tr><td><a href="#AZ-ST-008">AZ-ST-008</a></td><td>Recommended</td><td>Enable immutability policies for compliance-critical blob data</td></tr>
</tbody>
</table>

<hr />

## AZ-ST-001
Create Storage Account with shared key disabled, public blob access disabled, TLS 1.2, HTTPS-only, and public network access disabled

**Severity:** Required  
**Rationale:** Shared keys grant full account access and cannot be scoped; public blob access risks data exposure; TLS 1.2 is the minimum secure transport  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Storage/storageAccounts

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-storage-blob</td><td>Private endpoint for blob storage — required when publicNetworkAccess is Disabled</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.blob.core.windows.net</td><td>Private DNS zone for blob storage private endpoint resolution</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Storage Blob Data Contributor</td><td>Storage Blob Data Contributor role (ba92f5b4-2d11-453d-a403-e96b0029c9fe) for application identity</td></tr>
</tbody>
</table>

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

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-storage</td><td>Diagnostic settings for blob storage to Log Analytics</td></tr>
</tbody>
</table>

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
