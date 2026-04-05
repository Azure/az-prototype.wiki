# Recovery Services
Governance policies for Recovery Services

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Recovery Services vault with GRS, soft delete, and private endpoint</td><td>Production Recovery Services vault with geo-redundancy, immutability, and private connectivity</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use locally redundant storage for production Recovery Services vaults</td><td>Use GeoRedundant storage and enable cross-region restore</td></tr>
<tr><td>Do not disable soft delete or enhanced security</td><td>Keep both enabled for ransomware protection and accidental deletion recovery</td></tr>
</tbody>
</table>

### References

- [Recovery Services vault documentation](https://learn.microsoft.com/azure/backup/backup-azure-recovery-services-vault-overview)
- [Recovery Services vault security](https://learn.microsoft.com/azure/backup/security-overview)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-RSV-001">AZ-RSV-001</a></td><td>Required</td><td>Deploy Recovery Services vault with geo-redundant storage, soft delete, and immutability</td></tr>
<tr><td><a href="#AZ-RSV-002">AZ-RSV-002</a></td><td>Required</td><td>Configure storage replication as geo-redundant before protecting any items</td></tr>
<tr><td><a href="#AZ-RSV-003">AZ-RSV-003</a></td><td>Required</td><td>Create backup policies with daily backups and appropriate retention tiers</td></tr>
<tr><td><a href="#AZ-RSV-004">AZ-RSV-004</a></td><td>Recommended</td><td>Create private endpoint for Recovery Services vault</td></tr>
<tr><td><a href="#AZ-RSV-005">AZ-RSV-005</a></td><td>Recommended</td><td>Enable diagnostic settings for Recovery Services vault</td></tr>
</tbody>
</table>

<hr />

## AZ-RSV-001
Deploy Recovery Services vault with geo-redundant storage, soft delete, and immutability

**Severity:** Required  
**Rationale:** GRS protects against regional disasters; soft delete prevents accidental data loss; immutability prevents ransomware  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.RecoveryServices/vaults/backupPolicies</td><td>daily-vm-policy</td><td>Backup schedule and retention policy defining RPO and recovery tiers</td></tr>
<tr><td>Microsoft.RecoveryServices/vaults/backupFabrics/protectionContainers/protectedItems</td><td>protected-vm</td><td>Protected item registering a VM or resource for backup in the vault</td></tr>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-recovery-vault</td><td>Private endpoint for Recovery Services vault with groupId 'AzureBackup'</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.{region}.backup.windowsazure.com</td><td>Private DNS zone for Recovery Services vault backup endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-recovery-vault</td><td>Diagnostic settings routing backup job and alert logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-RSV-002
Configure storage replication as geo-redundant before protecting any items

**Severity:** Required  
**Rationale:** Storage replication cannot be changed after backup items are registered; GRS is required for DR  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults

<hr />

## AZ-RSV-003
Create backup policies with daily backups and appropriate retention tiers

**Severity:** Required  
**Rationale:** Backup policies define RPO, RTO, and retention compliance — they must match DR requirements  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.RecoveryServices/vaults</td><td>recovery-vault</td><td>Parent Recovery Services vault that owns this backup policy</td></tr>
</tbody>
</table>

<hr />

## AZ-RSV-004
Create private endpoint for Recovery Services vault

**Severity:** Recommended  
**Rationale:** Private endpoint ensures all backup traffic stays on the Azure backbone  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.{region}.backup.windowsazure.com</td><td>Private DNS zone for Recovery Services vault backup endpoint</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.blob.core.windows.net</td><td>Private DNS zone for backup data storage blob endpoint</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.queue.core.windows.net</td><td>Private DNS zone for backup communication queue endpoint</td></tr>
</tbody>
</table>

<hr />

## AZ-RSV-005
Enable diagnostic settings for Recovery Services vault

**Severity:** Recommended  
**Rationale:** Monitor backup job status, restore operations, and policy compliance  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.RecoveryServices/vaults

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Recovery Services diagnostic logs</td></tr>
</tbody>
</table>

<hr />
