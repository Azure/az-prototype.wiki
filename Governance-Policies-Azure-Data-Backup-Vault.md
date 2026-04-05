# Backup Vault
Governance policies for Backup Vault

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Backup Vault with GRS, immutability, and daily policy | Production Backup Vault with geo-redundancy, soft delete, and daily incremental backups |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use locally redundant storage for production backup vaults | Use GeoRedundant storage for cross-region protection |
| Do not disable soft delete on backup vaults | Keep soft delete enabled with at least 14 days retention |

### References

- [Backup Vault documentation](https://learn.microsoft.com/azure/backup/backup-vault-overview)
- [Backup Vault immutability](https://learn.microsoft.com/azure/backup/backup-azure-immutable-vault-concept)

<hr />

### Checks (3)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-BKV-001](#AZ-BKV-001)</span> | Required | Deploy Backup Vault with geo-redundant storage, immutability, and soft delete enabled |
| <span style="text-wrap:nowrap;">[AZ-BKV-002](#AZ-BKV-002)</span> | Required | Create backup policies with appropriate retention and schedule |
| <span style="text-wrap:nowrap;">[AZ-BKV-003](#AZ-BKV-003)</span> | Recommended | Enable diagnostic settings for Backup Vault operations |

<hr />

## AZ-BKV-001
Deploy Backup Vault with geo-redundant storage, immutability, and soft delete enabled

**Severity:** Required  
**Rationale:** GRS protects against regional outages; immutability prevents backup tampering; soft delete allows recovery  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataProtection/backupVaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.DataProtection/backupVaults/backupPolicies</span> | <span style="text-wrap:nowrap;">daily-retention-policy</span> | Backup policy defining retention schedule and RPO for protected resources |
| <span style="text-wrap:nowrap;">Microsoft.DataProtection/backupVaults/backupInstances</span> | <span style="text-wrap:nowrap;">backup-instance</span> | Backup instance linking a protected resource to the vault and policy |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Backup Contributor</span> | Grants Backup Vault identity permission to access source resources for backup |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-backup-vault</span> | Diagnostic settings routing backup job and policy logs to Log Analytics |

<hr />

## AZ-BKV-002
Create backup policies with appropriate retention and schedule

**Severity:** Required  
**Rationale:** Backup policies define RPO and retention — they must match business recovery requirements  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataProtection/backupVaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.DataProtection/backupVaults</span> | <span style="text-wrap:nowrap;">backup-vault</span> | Parent Backup Vault that owns this backup policy |

<hr />

## AZ-BKV-003
Enable diagnostic settings for Backup Vault operations

**Severity:** Recommended  
**Rationale:** Monitor backup job success/failure rates and restore operations  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.DataProtection/backupVaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Backup Vault diagnostic logs |

<hr />
