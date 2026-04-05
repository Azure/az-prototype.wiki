# Backup Vault
Governance policies for Backup Vault

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Backup Vault with GRS, immutability, and daily policy</td><td>Production Backup Vault with geo-redundancy, soft delete, and daily incremental backups</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use locally redundant storage for production backup vaults</td><td>Use GeoRedundant storage for cross-region protection</td></tr>
<tr><td>Do not disable soft delete on backup vaults</td><td>Keep soft delete enabled with at least 14 days retention</td></tr>
</tbody>
</table>

### References

- [Backup Vault documentation](https://learn.microsoft.com/azure/backup/backup-vault-overview)
- [Backup Vault immutability](https://learn.microsoft.com/azure/backup/backup-azure-immutable-vault-concept)

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-BKV-001">AZ-BKV-001</a></td><td>Required</td><td>Deploy Backup Vault with geo-redundant storage, immutability, and soft delete enabled</td></tr>
<tr><td><a href="#AZ-BKV-002">AZ-BKV-002</a></td><td>Required</td><td>Create backup policies with appropriate retention and schedule</td></tr>
<tr><td><a href="#AZ-BKV-003">AZ-BKV-003</a></td><td>Recommended</td><td>Enable diagnostic settings for Backup Vault operations</td></tr>
</tbody>
</table>

<hr />

## AZ-BKV-001
Deploy Backup Vault with geo-redundant storage, immutability, and soft delete enabled

**Severity:** Required  
**Rationale:** GRS protects against regional outages; immutability prevents backup tampering; soft delete allows recovery  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataProtection/backupVaults

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.DataProtection/backupVaults/backupPolicies</td><td>daily-retention-policy</td><td>Backup policy defining retention schedule and RPO for protected resources</td></tr>
<tr><td>Microsoft.DataProtection/backupVaults/backupInstances</td><td>backup-instance</td><td>Backup instance linking a protected resource to the vault and policy</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Backup Contributor</td><td>Grants Backup Vault identity permission to access source resources for backup</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-backup-vault</td><td>Diagnostic settings routing backup job and policy logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-BKV-002
Create backup policies with appropriate retention and schedule

**Severity:** Required  
**Rationale:** Backup policies define RPO and retention — they must match business recovery requirements  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataProtection/backupVaults

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.DataProtection/backupVaults</td><td>backup-vault</td><td>Parent Backup Vault that owns this backup policy</td></tr>
</tbody>
</table>

<hr />

## AZ-BKV-003
Enable diagnostic settings for Backup Vault operations

**Severity:** Recommended  
**Rationale:** Monitor backup job success/failure rates and restore operations  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.DataProtection/backupVaults

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Backup Vault diagnostic logs</td></tr>
</tbody>
</table>

<hr />
