# Recovery Services
Governance policies for Recovery Services

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Recovery Services vault with GRS, soft delete, and private endpoint | Production Recovery Services vault with geo-redundancy, immutability, and private connectivity |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use locally redundant storage for production Recovery Services vaults | Use GeoRedundant storage and enable cross-region restore |
| Do not disable soft delete or enhanced security | Keep both enabled for ransomware protection and accidental deletion recovery |

### References

- [Recovery Services vault documentation](https://learn.microsoft.com/azure/backup/backup-azure-recovery-services-vault-overview)
- [Recovery Services vault security](https://learn.microsoft.com/azure/backup/security-overview)

<hr />

### Checks (5)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-RSV-001](#AZ-RSV-001)</span> | Required | Deploy Recovery Services vault with geo-redundant storage, soft delete, and immutability |
| <span style="text-wrap:nowrap;">[AZ-RSV-002](#AZ-RSV-002)</span> | Required | Configure storage replication as geo-redundant before protecting any items |
| <span style="text-wrap:nowrap;">[AZ-RSV-003](#AZ-RSV-003)</span> | Required | Create backup policies with daily backups and appropriate retention tiers |
| <span style="text-wrap:nowrap;">[AZ-RSV-004](#AZ-RSV-004)</span> | Recommended | Create private endpoint for Recovery Services vault |
| <span style="text-wrap:nowrap;">[AZ-RSV-005](#AZ-RSV-005)</span> | Recommended | Enable diagnostic settings for Recovery Services vault |

<hr />

## AZ-RSV-001
Deploy Recovery Services vault with geo-redundant storage, soft delete, and immutability

**Severity:** Required  
**Rationale:** GRS protects against regional disasters; soft delete prevents accidental data loss; immutability prevents ransomware  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.RecoveryServices/vaults/backupPolicies</span> | <span style="text-wrap:nowrap;">daily-vm-policy</span> | Backup schedule and retention policy defining RPO and recovery tiers |
| <span style="text-wrap:nowrap;">Microsoft.RecoveryServices/vaults/backupFabrics/protectionContainers/protectedItems</span> | <span style="text-wrap:nowrap;">protected-vm</span> | Protected item registering a VM or resource for backup in the vault |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-recovery-vault</span> | Private endpoint for Recovery Services vault with groupId 'AzureBackup' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.{region}.backup.windowsazure.com</span> | Private DNS zone for Recovery Services vault backup endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-recovery-vault</span> | Diagnostic settings routing backup job and alert logs to Log Analytics |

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

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.RecoveryServices/vaults</span> | <span style="text-wrap:nowrap;">recovery-vault</span> | Parent Recovery Services vault that owns this backup policy |

<hr />

## AZ-RSV-004
Create private endpoint for Recovery Services vault

**Severity:** Recommended  
**Rationale:** Private endpoint ensures all backup traffic stays on the Azure backbone  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.{region}.backup.windowsazure.com</span> | Private DNS zone for Recovery Services vault backup endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.blob.core.windows.net</span> | Private DNS zone for backup data storage blob endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.queue.core.windows.net</span> | Private DNS zone for backup communication queue endpoint |

<hr />

## AZ-RSV-005
Enable diagnostic settings for Recovery Services vault

**Severity:** Recommended  
**Rationale:** Monitor backup job status, restore operations, and policy compliance  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.RecoveryServices/vaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Recovery Services diagnostic logs |

<hr />
