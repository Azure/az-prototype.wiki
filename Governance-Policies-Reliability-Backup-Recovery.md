# Backup Recovery
Governance policies for Backup Recovery

**Domain:** `reliability`

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Deploying databases without any backup configuration | Configure automated backups with retention matching environment tier (7+ days dev, 30+ days prod) |
| Using locally-redundant backup storage for production workloads | Use geo-redundant backup storage (GRS) for Recovery Services vaults and SQL databases |
| Deploying VMs without Recovery Services vault protection | Protect every production VM with a Recovery Services vault backup policy |
| Setting backup retention to the minimum without business justification | Set retention based on recovery requirements — 14+ days short-term, 12+ months long-term for production |
| Using Cosmos DB Periodic backup mode for production | Use Continuous backup mode for near-zero RPO and point-in-time restore capability |
| Disabling Key Vault purge protection | Always enable purge protection — it prevents permanent destruction of secrets, keys, and certificates |

### References

- [Azure Well-Architected Framework — Design for recovery](https://learn.microsoft.com/azure/well-architected/reliability/recovery-design)
- [SQL Database automated backups](https://learn.microsoft.com/azure/azure-sql/database/automated-backups-overview)
- [Cosmos DB continuous backup](https://learn.microsoft.com/azure/cosmos-db/continuous-backup-restore-introduction)
- [Recovery Services vault overview](https://learn.microsoft.com/azure/backup/backup-azure-recovery-services-vault-overview)
- [PostgreSQL Flexible backup and restore](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-backup-restore)

<hr />

### Checks (50)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-001](#WAF-REL-BKP-001)</span> | Required | Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-001](#WAF-REL-BKP-001)</span> | Required | Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-001](#WAF-REL-BKP-001)</span> | Required | Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-001](#WAF-REL-BKP-001)</span> | Required | Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-001](#WAF-REL-BKP-001)</span> | Required | Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-001](#WAF-REL-BKP-001)</span> | Required | Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-001](#WAF-REL-BKP-001)</span> | Required | Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-001](#WAF-REL-BKP-001)</span> | Required | Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-001](#WAF-REL-BKP-001)</span> | Required | Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-001](#WAF-REL-BKP-001)</span> | Required | Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-002](#WAF-REL-BKP-002)</span> | Required | Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-002](#WAF-REL-BKP-002)</span> | Required | Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-002](#WAF-REL-BKP-002)</span> | Required | Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-002](#WAF-REL-BKP-002)</span> | Required | Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-002](#WAF-REL-BKP-002)</span> | Required | Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-002](#WAF-REL-BKP-002)</span> | Required | Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-002](#WAF-REL-BKP-002)</span> | Required | Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-002](#WAF-REL-BKP-002)</span> | Required | Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-002](#WAF-REL-BKP-002)</span> | Required | Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-002](#WAF-REL-BKP-002)</span> | Required | Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-003](#WAF-REL-BKP-003)</span> | Required | Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-003](#WAF-REL-BKP-003)</span> | Required | Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-003](#WAF-REL-BKP-003)</span> | Required | Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-003](#WAF-REL-BKP-003)</span> | Required | Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-003](#WAF-REL-BKP-003)</span> | Required | Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-003](#WAF-REL-BKP-003)</span> | Required | Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-003](#WAF-REL-BKP-003)</span> | Required | Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-003](#WAF-REL-BKP-003)</span> | Required | Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-003](#WAF-REL-BKP-003)</span> | Required | Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-003](#WAF-REL-BKP-003)</span> | Required | Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-004](#WAF-REL-BKP-004)</span> | Required | Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-004](#WAF-REL-BKP-004)</span> | Required | Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-004](#WAF-REL-BKP-004)</span> | Required | Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-004](#WAF-REL-BKP-004)</span> | Required | Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-004](#WAF-REL-BKP-004)</span> | Required | Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-004](#WAF-REL-BKP-004)</span> | Required | Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-004](#WAF-REL-BKP-004)</span> | Required | Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-004](#WAF-REL-BKP-004)</span> | Required | Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-004](#WAF-REL-BKP-004)</span> | Required | Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-004](#WAF-REL-BKP-004)</span> | Required | Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-005](#WAF-REL-BKP-005)</span> | Recommended | Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-005](#WAF-REL-BKP-005)</span> | Recommended | Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-005](#WAF-REL-BKP-005)</span> | Recommended | Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-005](#WAF-REL-BKP-005)</span> | Recommended | Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-005](#WAF-REL-BKP-005)</span> | Recommended | Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-005](#WAF-REL-BKP-005)</span> | Recommended | Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-005](#WAF-REL-BKP-005)</span> | Recommended | Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-005](#WAF-REL-BKP-005)</span> | Recommended | Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-005](#WAF-REL-BKP-005)</span> | Recommended | Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health. |
| <span style="text-wrap:nowrap;">[WAF-REL-BKP-005](#WAF-REL-BKP-005)</span> | Recommended | Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health. |

<hr />

## WAF-REL-BKP-001
Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration.

**Severity:** Required  
**Rationale:** Data loss is the most severe reliability failure.  Automated backups are the last line of defense against accidental deletion, corruption, ransomware, and application bugs.  Manual backups are unreliable because they depend on human discipline.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-REL-BKP-001
Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration.

**Severity:** Required  
**Rationale:** Data loss is the most severe reliability failure.  Automated backups are the last line of defense against accidental deletion, corruption, ransomware, and application bugs.  Manual backups are unreliable because they depend on human discipline.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-REL-BKP-001
Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration.

**Severity:** Required  
**Rationale:** Data loss is the most severe reliability failure.  Automated backups are the last line of defense against accidental deletion, corruption, ransomware, and application bugs.  Manual backups are unreliable because they depend on human discipline.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-REL-BKP-001
Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration.

**Severity:** Required  
**Rationale:** Data loss is the most severe reliability failure.  Automated backups are the last line of defense against accidental deletion, corruption, ransomware, and application bugs.  Manual backups are unreliable because they depend on human discipline.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforMySQL/flexibleServers

<hr />

## WAF-REL-BKP-001
Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration.

**Severity:** Required  
**Rationale:** Data loss is the most severe reliability failure.  Automated backups are the last line of defense against accidental deletion, corruption, ransomware, and application bugs.  Manual backups are unreliable because they depend on human discipline.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases
- Microsoft.Sql/servers/databases/backupShortTermRetentionPolicies
- Microsoft.Sql/servers/databases/backupLongTermRetentionPolicies
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Storage/storageAccounts/blobServices
- Microsoft.KeyVault/vaults

<hr />

## WAF-REL-BKP-001
Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration.

**Severity:** Required  
**Rationale:** Data loss is the most severe reliability failure.  Automated backups are the last line of defense against accidental deletion, corruption, ransomware, and application bugs.  Manual backups are unreliable because they depend on human discipline.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-REL-BKP-001
Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration.

**Severity:** Required  
**Rationale:** Data loss is the most severe reliability failure.  Automated backups are the last line of defense against accidental deletion, corruption, ransomware, and application bugs.  Manual backups are unreliable because they depend on human discipline.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults

<hr />

## WAF-REL-BKP-001
Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration.

**Severity:** Required  
**Rationale:** Data loss is the most severe reliability failure.  Automated backups are the last line of defense against accidental deletion, corruption, ransomware, and application bugs.  Manual backups are unreliable because they depend on human discipline.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataProtection/backupVaults

<hr />

## WAF-REL-BKP-001
Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration.

**Severity:** Required  
**Rationale:** Data loss is the most severe reliability failure.  Automated backups are the last line of defense against accidental deletion, corruption, ransomware, and application bugs.  Manual backups are unreliable because they depend on human discipline.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-REL-BKP-001
Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration.

**Severity:** Required  
**Rationale:** Data loss is the most severe reliability failure.  Automated backups are the last line of defense against accidental deletion, corruption, ransomware, and application bugs.  Manual backups are unreliable because they depend on human discipline.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-REL-BKP-002
Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability.

**Severity:** Required  
**Rationale:** Recovery Services vault is the central backup management plane for VMs, SQL in VMs, and file shares.  Without vault protection, VM data is lost on disk failure or accidental deletion.  GRS ensures backups survive regional disasters.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoint for Recovery Services vault (groupId: AzureBackup) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.service.azure.com</span> | Private DNS zone privatelink.{region}.backup.windowsazure.com for vault private endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Diagnostic settings to route vault operation logs and backup health to Log Analytics |

<hr />

## WAF-REL-BKP-002
Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability.

**Severity:** Required  
**Rationale:** Recovery Services vault is the central backup management plane for VMs, SQL in VMs, and file shares.  Without vault protection, VM data is lost on disk failure or accidental deletion.  GRS ensures backups survive regional disasters.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoint for Recovery Services vault (groupId: AzureBackup) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.service.azure.com</span> | Private DNS zone privatelink.{region}.backup.windowsazure.com for vault private endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Diagnostic settings to route vault operation logs and backup health to Log Analytics |

<hr />

## WAF-REL-BKP-002
Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability.

**Severity:** Required  
**Rationale:** Recovery Services vault is the central backup management plane for VMs, SQL in VMs, and file shares.  Without vault protection, VM data is lost on disk failure or accidental deletion.  GRS ensures backups survive regional disasters.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoint for Recovery Services vault (groupId: AzureBackup) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.service.azure.com</span> | Private DNS zone privatelink.{region}.backup.windowsazure.com for vault private endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Diagnostic settings to route vault operation logs and backup health to Log Analytics |

<hr />

## WAF-REL-BKP-002
Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability.

**Severity:** Required  
**Rationale:** Recovery Services vault is the central backup management plane for VMs, SQL in VMs, and file shares.  Without vault protection, VM data is lost on disk failure or accidental deletion.  GRS ensures backups survive regional disasters.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforMySQL/flexibleServers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoint for Recovery Services vault (groupId: AzureBackup) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.service.azure.com</span> | Private DNS zone privatelink.{region}.backup.windowsazure.com for vault private endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Diagnostic settings to route vault operation logs and backup health to Log Analytics |

<hr />

## WAF-REL-BKP-002
Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability.

**Severity:** Required  
**Rationale:** Recovery Services vault is the central backup management plane for VMs, SQL in VMs, and file shares.  Without vault protection, VM data is lost on disk failure or accidental deletion.  GRS ensures backups survive regional disasters.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults
- Microsoft.RecoveryServices/vaults/backupstorageconfig
- Microsoft.RecoveryServices/vaults/backupPolicies
- Microsoft.RecoveryServices/vaults/backupFabrics/protectionContainers/protectedItems

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoint for Recovery Services vault (groupId: AzureBackup) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.service.azure.com</span> | Private DNS zone privatelink.{region}.backup.windowsazure.com for vault private endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Diagnostic settings to route vault operation logs and backup health to Log Analytics |

<hr />

## WAF-REL-BKP-002
Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability.

**Severity:** Required  
**Rationale:** Recovery Services vault is the central backup management plane for VMs, SQL in VMs, and file shares.  Without vault protection, VM data is lost on disk failure or accidental deletion.  GRS ensures backups survive regional disasters.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.KeyVault/vaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoint for Recovery Services vault (groupId: AzureBackup) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.service.azure.com</span> | Private DNS zone privatelink.{region}.backup.windowsazure.com for vault private endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Diagnostic settings to route vault operation logs and backup health to Log Analytics |

<hr />

## WAF-REL-BKP-002
Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability.

**Severity:** Required  
**Rationale:** Recovery Services vault is the central backup management plane for VMs, SQL in VMs, and file shares.  Without vault protection, VM data is lost on disk failure or accidental deletion.  GRS ensures backups survive regional disasters.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoint for Recovery Services vault (groupId: AzureBackup) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.service.azure.com</span> | Private DNS zone privatelink.{region}.backup.windowsazure.com for vault private endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Diagnostic settings to route vault operation logs and backup health to Log Analytics |

<hr />

## WAF-REL-BKP-002
Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability.

**Severity:** Required  
**Rationale:** Recovery Services vault is the central backup management plane for VMs, SQL in VMs, and file shares.  Without vault protection, VM data is lost on disk failure or accidental deletion.  GRS ensures backups survive regional disasters.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataProtection/backupVaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoint for Recovery Services vault (groupId: AzureBackup) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.service.azure.com</span> | Private DNS zone privatelink.{region}.backup.windowsazure.com for vault private endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Diagnostic settings to route vault operation logs and backup health to Log Analytics |

<hr />

## WAF-REL-BKP-002
Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability.

**Severity:** Required  
**Rationale:** Recovery Services vault is the central backup management plane for VMs, SQL in VMs, and file shares.  Without vault protection, VM data is lost on disk failure or accidental deletion.  GRS ensures backups survive regional disasters.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoint for Recovery Services vault (groupId: AzureBackup) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.service.azure.com</span> | Private DNS zone privatelink.{region}.backup.windowsazure.com for vault private endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Diagnostic settings to route vault operation logs and backup health to Log Analytics |

<hr />

## WAF-REL-BKP-002
Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability.

**Severity:** Required  
**Rationale:** Recovery Services vault is the central backup management plane for VMs, SQL in VMs, and file shares.  Without vault protection, VM data is lost on disk failure or accidental deletion.  GRS ensures backups survive regional disasters.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoint for Recovery Services vault (groupId: AzureBackup) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.service.azure.com</span> | Private DNS zone privatelink.{region}.backup.windowsazure.com for vault private endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Diagnostic settings to route vault operation logs and backup health to Log Analytics |

<hr />

## WAF-REL-BKP-003
Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional.

**Severity:** Required  
**Rationale:** PITR enables recovery to the exact moment before a data-corrupting event.  Traditional full-backup restore loses all data since the last backup (hours of RPO).  PITR provides near-zero RPO (seconds for Cosmos, minutes for SQL/PostgreSQL).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-REL-BKP-003
Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional.

**Severity:** Required  
**Rationale:** PITR enables recovery to the exact moment before a data-corrupting event.  Traditional full-backup restore loses all data since the last backup (hours of RPO).  PITR provides near-zero RPO (seconds for Cosmos, minutes for SQL/PostgreSQL).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-REL-BKP-003
Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional.

**Severity:** Required  
**Rationale:** PITR enables recovery to the exact moment before a data-corrupting event.  Traditional full-backup restore loses all data since the last backup (hours of RPO).  PITR provides near-zero RPO (seconds for Cosmos, minutes for SQL/PostgreSQL).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-REL-BKP-003
Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional.

**Severity:** Required  
**Rationale:** PITR enables recovery to the exact moment before a data-corrupting event.  Traditional full-backup restore loses all data since the last backup (hours of RPO).  PITR provides near-zero RPO (seconds for Cosmos, minutes for SQL/PostgreSQL).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforMySQL/flexibleServers

<hr />

## WAF-REL-BKP-003
Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional.

**Severity:** Required  
**Rationale:** PITR enables recovery to the exact moment before a data-corrupting event.  Traditional full-backup restore loses all data since the last backup (hours of RPO).  PITR provides near-zero RPO (seconds for Cosmos, minutes for SQL/PostgreSQL).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases/backupShortTermRetentionPolicies
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-REL-BKP-003
Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional.

**Severity:** Required  
**Rationale:** PITR enables recovery to the exact moment before a data-corrupting event.  Traditional full-backup restore loses all data since the last backup (hours of RPO).  PITR provides near-zero RPO (seconds for Cosmos, minutes for SQL/PostgreSQL).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-REL-BKP-003
Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional.

**Severity:** Required  
**Rationale:** PITR enables recovery to the exact moment before a data-corrupting event.  Traditional full-backup restore loses all data since the last backup (hours of RPO).  PITR provides near-zero RPO (seconds for Cosmos, minutes for SQL/PostgreSQL).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults

<hr />

## WAF-REL-BKP-003
Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional.

**Severity:** Required  
**Rationale:** PITR enables recovery to the exact moment before a data-corrupting event.  Traditional full-backup restore loses all data since the last backup (hours of RPO).  PITR provides near-zero RPO (seconds for Cosmos, minutes for SQL/PostgreSQL).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataProtection/backupVaults

<hr />

## WAF-REL-BKP-003
Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional.

**Severity:** Required  
**Rationale:** PITR enables recovery to the exact moment before a data-corrupting event.  Traditional full-backup restore loses all data since the last backup (hours of RPO).  PITR provides near-zero RPO (seconds for Cosmos, minutes for SQL/PostgreSQL).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-REL-BKP-003
Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional.

**Severity:** Required  
**Rationale:** PITR enables recovery to the exact moment before a data-corrupting event.  Traditional full-backup restore loses all data since the last backup (hours of RPO).  PITR provides near-zero RPO (seconds for Cosmos, minutes for SQL/PostgreSQL).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-REL-BKP-004
Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage.

**Severity:** Required  
**Rationale:** Locally-redundant backups are lost in a regional disaster (earthquake, flood, extended power outage).  Geo-redundant backups are replicated to the Azure paired region, ensuring recovery even when the entire primary region is unavailable.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-REL-BKP-004
Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage.

**Severity:** Required  
**Rationale:** Locally-redundant backups are lost in a regional disaster (earthquake, flood, extended power outage).  Geo-redundant backups are replicated to the Azure paired region, ensuring recovery even when the entire primary region is unavailable.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-REL-BKP-004
Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage.

**Severity:** Required  
**Rationale:** Locally-redundant backups are lost in a regional disaster (earthquake, flood, extended power outage).  Geo-redundant backups are replicated to the Azure paired region, ensuring recovery even when the entire primary region is unavailable.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-REL-BKP-004
Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage.

**Severity:** Required  
**Rationale:** Locally-redundant backups are lost in a regional disaster (earthquake, flood, extended power outage).  Geo-redundant backups are replicated to the Azure paired region, ensuring recovery even when the entire primary region is unavailable.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforMySQL/flexibleServers

<hr />

## WAF-REL-BKP-004
Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage.

**Severity:** Required  
**Rationale:** Locally-redundant backups are lost in a regional disaster (earthquake, flood, extended power outage).  Geo-redundant backups are replicated to the Azure paired region, ensuring recovery even when the entire primary region is unavailable.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Storage/storageAccounts
- Microsoft.RecoveryServices/vaults/backupstorageconfig

<hr />

## WAF-REL-BKP-004
Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage.

**Severity:** Required  
**Rationale:** Locally-redundant backups are lost in a regional disaster (earthquake, flood, extended power outage).  Geo-redundant backups are replicated to the Azure paired region, ensuring recovery even when the entire primary region is unavailable.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-REL-BKP-004
Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage.

**Severity:** Required  
**Rationale:** Locally-redundant backups are lost in a regional disaster (earthquake, flood, extended power outage).  Geo-redundant backups are replicated to the Azure paired region, ensuring recovery even when the entire primary region is unavailable.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults

<hr />

## WAF-REL-BKP-004
Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage.

**Severity:** Required  
**Rationale:** Locally-redundant backups are lost in a regional disaster (earthquake, flood, extended power outage).  Geo-redundant backups are replicated to the Azure paired region, ensuring recovery even when the entire primary region is unavailable.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataProtection/backupVaults

<hr />

## WAF-REL-BKP-004
Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage.

**Severity:** Required  
**Rationale:** Locally-redundant backups are lost in a regional disaster (earthquake, flood, extended power outage).  Geo-redundant backups are replicated to the Azure paired region, ensuring recovery even when the entire primary region is unavailable.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-REL-BKP-004
Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage.

**Severity:** Required  
**Rationale:** Locally-redundant backups are lost in a regional disaster (earthquake, flood, extended power outage).  Geo-redundant backups are replicated to the Azure paired region, ensuring recovery even when the entire primary region is unavailable.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-REL-BKP-005
Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health.

**Severity:** Recommended  
**Rationale:** Untested backups frequently fail at restore time due to corruption, missing dependencies, or configuration drift.  Regular restore testing proves recoverability and measures actual RTO.  Backup health monitoring catches failures before they become critical.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for backup failure notifications (email, SMS, webhook) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings on Recovery Services vault to send backup logs to Log Analytics |

<hr />

## WAF-REL-BKP-005
Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health.

**Severity:** Recommended  
**Rationale:** Untested backups frequently fail at restore time due to corruption, missing dependencies, or configuration drift.  Regular restore testing proves recoverability and measures actual RTO.  Backup health monitoring catches failures before they become critical.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for backup failure notifications (email, SMS, webhook) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings on Recovery Services vault to send backup logs to Log Analytics |

<hr />

## WAF-REL-BKP-005
Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health.

**Severity:** Recommended  
**Rationale:** Untested backups frequently fail at restore time due to corruption, missing dependencies, or configuration drift.  Regular restore testing proves recoverability and measures actual RTO.  Backup health monitoring catches failures before they become critical.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for backup failure notifications (email, SMS, webhook) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings on Recovery Services vault to send backup logs to Log Analytics |

<hr />

## WAF-REL-BKP-005
Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health.

**Severity:** Recommended  
**Rationale:** Untested backups frequently fail at restore time due to corruption, missing dependencies, or configuration drift.  Regular restore testing proves recoverability and measures actual RTO.  Backup health monitoring catches failures before they become critical.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforMySQL/flexibleServers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for backup failure notifications (email, SMS, webhook) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings on Recovery Services vault to send backup logs to Log Analytics |

<hr />

## WAF-REL-BKP-005
Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health.

**Severity:** Recommended  
**Rationale:** Untested backups frequently fail at restore time due to corruption, missing dependencies, or configuration drift.  Regular restore testing proves recoverability and measures actual RTO.  Backup health monitoring catches failures before they become critical.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Insights/scheduledQueryRules

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for backup failure notifications (email, SMS, webhook) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings on Recovery Services vault to send backup logs to Log Analytics |

<hr />

## WAF-REL-BKP-005
Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health.

**Severity:** Recommended  
**Rationale:** Untested backups frequently fail at restore time due to corruption, missing dependencies, or configuration drift.  Regular restore testing proves recoverability and measures actual RTO.  Backup health monitoring catches failures before they become critical.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.KeyVault/vaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for backup failure notifications (email, SMS, webhook) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings on Recovery Services vault to send backup logs to Log Analytics |

<hr />

## WAF-REL-BKP-005
Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health.

**Severity:** Recommended  
**Rationale:** Untested backups frequently fail at restore time due to corruption, missing dependencies, or configuration drift.  Regular restore testing proves recoverability and measures actual RTO.  Backup health monitoring catches failures before they become critical.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.RecoveryServices/vaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for backup failure notifications (email, SMS, webhook) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings on Recovery Services vault to send backup logs to Log Analytics |

<hr />

## WAF-REL-BKP-005
Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health.

**Severity:** Recommended  
**Rationale:** Untested backups frequently fail at restore time due to corruption, missing dependencies, or configuration drift.  Regular restore testing proves recoverability and measures actual RTO.  Backup health monitoring catches failures before they become critical.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataProtection/backupVaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for backup failure notifications (email, SMS, webhook) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings on Recovery Services vault to send backup logs to Log Analytics |

<hr />

## WAF-REL-BKP-005
Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health.

**Severity:** Recommended  
**Rationale:** Untested backups frequently fail at restore time due to corruption, missing dependencies, or configuration drift.  Regular restore testing proves recoverability and measures actual RTO.  Backup health monitoring catches failures before they become critical.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for backup failure notifications (email, SMS, webhook) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings on Recovery Services vault to send backup logs to Log Analytics |

<hr />

## WAF-REL-BKP-005
Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health.

**Severity:** Recommended  
**Rationale:** Untested backups frequently fail at restore time due to corruption, missing dependencies, or configuration drift.  Regular restore testing proves recoverability and measures actual RTO.  Backup health monitoring catches failures before they become critical.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for backup failure notifications (email, SMS, webhook) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings on Recovery Services vault to send backup logs to Log Analytics |

<hr />
