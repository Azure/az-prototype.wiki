# Azure Data Services Policies

**16 services, 80 rules**

---

## Azure Sql

**File**: `azure-sql.policy.yaml`
**Services**: sql-database

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-SQL-001 | **[required]** Create SQL Server with AAD-only authentication via separate child resources<br /><br />NEVER: NEVER put administrators or azureADOnlyAuthentications inline in the server body — they MUST be separate child resources<br />NEVER: NEVER set administratorLogin or administratorLoginPassword on the server — these enable SQL auth<br />NEVER: NEVER use SQL DB Contributor role for data access — use T-SQL contained users (CREATE USER [app-identity] FROM EXTERNAL PROVIDER)<br />NEVER: NEVER use uuid() for role assignment names — use uuidv5() with deterministic seeds derived from resource IDs | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-SQL-002 | **[required]** Create SQL Database with appropriate SKU and settings | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-SQL-003 | **[required]** Enable Transparent Data Encryption (TDE) on every database | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-SQL-004 | **[required]** Enable Advanced Threat Protection on the SQL Server | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-SQL-005 | **[required]** Disable public network access and enforce TLS 1.2 minimum<br /><br />NEVER: NEVER set publicNetworkAccess to Enabled<br />NEVER: NEVER create firewall rules allowing 0.0.0.0-255.255.255.255<br />NEVER: NEVER set minimalTlsVersion below 1.2 | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-SQL-006 | **[required]** Enable diagnostic settings to Log Analytics workspace | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-SQL-007 | **[recommended]** Use serverless tier (GP_S_Gen5) for POC and dev/test workloads | `cloud-architect`, `cost-analyst`, `terraform-agent`, `bicep-agent` |
| AZ-SQL-008 | **[required]** Enable SQL Database auditing on the logical server | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-SQL-009 | **[recommended]** Enable SQL Vulnerability Assessment on the SQL Server | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-SQL-010 | **[recommended]** Configure zone redundancy for Business Critical or Premium tier databases<br /><br />NEVER: NEVER disable zone redundancy on Business Critical tier databases in production | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| AZ-SQL-011 | **[recommended]** Use failover groups for automatic geo-failover of critical databases | `cloud-architect`, `terraform-agent`, `bicep-agent` |

### Anti-Patterns

- **Don't**: Do not use SQL authentication with username/password
  **Instead**: Use Microsoft Entra (Azure AD) authentication with managed identity
- **Don't**: Do not set firewall rule 0.0.0.0-255.255.255.255
  **Instead**: Use private endpoints for all connectivity
- **Don't**: Do not put administrators inline in the server body
  **Instead**: Create Microsoft.Sql/servers/administrators and Microsoft.Sql/servers/azureADOnlyAuthentications as separate child resources
- **Don't**: Do not use SQL DB Contributor role for application data access
  **Instead**: Use T-SQL contained users: CREATE USER [app-identity] FROM EXTERNAL PROVIDER

<details><summary>References</summary>

- [SQL Database security best practices](https://learn.microsoft.com/azure/azure-sql/database/security-best-practice)
- [Azure SQL private endpoints](https://learn.microsoft.com/azure/azure-sql/database/private-endpoint-overview)
- [AAD-only authentication](https://learn.microsoft.com/azure/azure-sql/database/authentication-azure-ad-only-authentication)
- [WAF: Azure SQL Database service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-sql-database)
- [SQL Database auditing](https://learn.microsoft.com/azure/azure-sql/database/auditing-overview)
- [SQL vulnerability assessment](https://learn.microsoft.com/azure/azure-sql/database/sql-vulnerability-assessment)
- [SQL Database failover groups](https://learn.microsoft.com/azure/azure-sql/database/auto-failover-group-overview)

</details>

---

## Backup Vault

**File**: `backup-vault.policy.yaml`
**Services**: backup-vault

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-BKV-001 | **[required]** Deploy Backup Vault with geo-redundant storage, immutability, and soft delete enabled<br /><br />NEVER: Do not use LocallyRedundant storage for production backups — data loss on regional failure<br />NEVER: Do not disable soft delete — backups cannot be recovered after accidental deletion<br />NEVER: Do not set immutability state to Disabled without explicit business justification | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-BKV-002 | **[required]** Create backup policies with appropriate retention and schedule<br /><br />NEVER: Do not set retention below 7 days for production backups<br />NEVER: Do not use full backup type when incremental is available — it wastes storage | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-BKV-003 | **[recommended]** Enable diagnostic settings for Backup Vault operations<br /><br />NEVER: Do not omit AddonAzureBackupJobs logs — they track backup success and failure | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use locally redundant storage for production backup vaults
  **Instead**: Use GeoRedundant storage for cross-region protection
- **Don't**: Do not disable soft delete on backup vaults
  **Instead**: Keep soft delete enabled with at least 14 days retention

<details><summary>References</summary>

- [Backup Vault documentation](https://learn.microsoft.com/azure/backup/backup-vault-overview)
- [Backup Vault immutability](https://learn.microsoft.com/azure/backup/backup-azure-immutable-vault-concept)

</details>

---

## Cosmos Db

**File**: `cosmos-db.policy.yaml`
**Services**: cosmos-db

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-CDB-001 | **[required]** Create Cosmos DB account with Entra RBAC and local auth disabled<br /><br />NEVER: NEVER set disableLocalAuth to false — all access must use Entra RBAC<br />NEVER: NEVER use account-level keys (listKeys) for application access<br />NEVER: NEVER use Strong consistency for POC workloads — use Session or Eventual<br />NEVER: NEVER set publicNetworkAccess to Enabled | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-CDB-002 | **[recommended]** Do not use Strong consistency for POC workloads | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| AZ-CDB-003 | **[recommended]** Use autoscale throughput for variable workloads or serverless for POC | `cloud-architect`, `terraform-agent`, `bicep-agent`, `cost-analyst` |
| AZ-CDB-004 | **[recommended]** Design partition keys based on query patterns, not just cardinality | `cloud-architect`, `app-developer` |
| AZ-CDB-005 | **[recommended]** Enable continuous backup for point-in-time restore<br /><br />NEVER: NEVER use Periodic backup for production workloads when Continuous is available — it provides inferior RPO | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| AZ-CDB-006 | **[recommended]** Configure availability zone support on the Cosmos DB account | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| AZ-CDB-007 | **[recommended]** Enable Microsoft Defender for Cosmos DB | `cloud-architect`, `security-reviewer` |
| AZ-CDB-008 | **[recommended]** Configure multi-region replication for critical workloads | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| AZ-CDB-009 | **[recommended]** Implement TTL (time-to-live) on containers with transient data | `cloud-architect`, `app-developer`, `terraform-agent`, `bicep-agent` |
| AZ-CDB-010 | **[required]** Enable diagnostic settings to Log Analytics workspace | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use account-level keys for application access
  **Instead**: Use Microsoft Entra RBAC with managed identity and Cosmos DB Built-in Data Contributor role
- **Don't**: Do not use unlimited containers without TTL policy
  **Instead**: Set TTL on containers with transient data
- **Don't**: Do not use Strong consistency unless explicitly justified
  **Instead**: Use Session consistency for most workloads

<details><summary>References</summary>

- [Cosmos DB security baseline](https://learn.microsoft.com/azure/cosmos-db/security-baseline)
- [Cosmos DB RBAC](https://learn.microsoft.com/azure/cosmos-db/how-to-setup-rbac)
- [Cosmos DB private endpoints](https://learn.microsoft.com/azure/cosmos-db/how-to-configure-private-endpoints)
- [WAF: Cosmos DB service guide](https://learn.microsoft.com/azure/well-architected/service-guides/cosmos-db)
- [Cosmos DB continuous backup](https://learn.microsoft.com/azure/cosmos-db/continuous-backup-restore-introduction)
- [Cosmos DB availability zones](https://learn.microsoft.com/azure/reliability/reliability-cosmos-db-nosql)

</details>

---

## Data Factory

**File**: `data-factory.policy.yaml`
**Services**: data-factory

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-ADF-001 | **[required]** Deploy Data Factory with managed identity, managed VNet integration, and public access disabled<br /><br />NEVER: Do not enable publicNetworkAccess — use private endpoints<br />NEVER: Do not store credentials in linked services — use managed identity or Key Vault references<br />NEVER: Do not use self-hosted IR when managed VNet IR is sufficient | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ADF-002 | **[required]** Configure managed virtual network for integration runtime<br /><br />NEVER: Do not use the default Azure IR without managed VNet — data traffic flows over public internet | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ADF-003 | **[required]** Use Key Vault linked service for all secrets and connection strings<br /><br />NEVER: Do not store passwords or connection strings directly in linked service definitions<br />NEVER: Do not grant Key Vault Administrator to ADF — use least-privilege Secrets User role | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-ADF-004 | **[recommended]** Enable diagnostic settings for pipeline runs and activity logs<br /><br />NEVER: Do not omit PipelineRuns and ActivityRuns logs — they are essential for debugging ETL failures | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not store credentials in Data Factory linked service definitions
  **Instead**: Use Key Vault linked service with managed identity for all secrets
- **Don't**: Do not use the public Azure IR for production data movement
  **Instead**: Configure managed virtual network integration runtime

<details><summary>References</summary>

- [Data Factory documentation](https://learn.microsoft.com/azure/data-factory/introduction)
- [Data Factory managed virtual network](https://learn.microsoft.com/azure/data-factory/managed-virtual-network-private-endpoint)

</details>

---

## Databricks

**File**: `databricks.policy.yaml`
**Services**: databricks

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-DBR-001 | **[required]** Deploy Databricks workspace with Premium SKU, VNet injection, and public access disabled<br /><br />NEVER: Do not use Standard SKU — it lacks RBAC, audit logging, and CMK support<br />NEVER: Do not enable publicNetworkAccess — use private endpoints for workspace access<br />NEVER: Do not set enableNoPublicIp to false — cluster nodes should not have public IPs<br />NEVER: Do not deploy Databricks without VNet injection | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-DBR-002 | **[required]** Create two dedicated subnets delegated to Databricks with required NSG rules<br /><br />NEVER: Do not share Databricks subnets with other resources<br />NEVER: Do not use subnets smaller than /26 — Databricks needs IP space for cluster nodes | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-DBR-003 | **[recommended]** Create private endpoints for workspace UI/API and browser authentication<br /><br />NEVER: Do not skip the browser_authentication private endpoint — web UI access requires it | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-DBR-004 | **[recommended]** Enable diagnostic settings for Databricks workspace<br /><br />NEVER: Do not omit accounts logs — they track authentication and authorization events | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not deploy Databricks without VNet injection
  **Instead**: Use customVirtualNetworkId parameter with dedicated subnets
- **Don't**: Do not use Standard SKU for production
  **Instead**: Use Premium SKU for RBAC, audit logging, and CMK support

<details><summary>References</summary>

- [Databricks VNet injection](https://learn.microsoft.com/azure/databricks/administration-guide/cloud-configurations/azure/vnet-inject)
- [Databricks security best practices](https://learn.microsoft.com/azure/databricks/security/best-practices)

</details>

---

## Event Grid

**File**: `event-grid.policy.yaml`
**Services**: event-grid

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-EG-001 | **[required]** Deploy Event Grid topic with managed identity, TLS 1.2, local auth disabled, and public access off<br /><br />NEVER: Do not enable publicNetworkAccess — use private endpoints<br />NEVER: Do not enable local auth (SAS keys) — use Entra RBAC<br />NEVER: Do not allow TLS versions below 1.2 | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-EG-002 | **[required]** Configure event subscriptions with dead-letter destination and retry policy<br /><br />NEVER: Do not create event subscriptions without a dead-letter destination<br />NEVER: Do not set maxDeliveryAttempts to 1 — transient failures will immediately discard events<br />NEVER: Do not hardcode webhook URLs with embedded credentials | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-EG-003 | **[recommended]** Use managed identity for event delivery to Azure destinations<br /><br />NEVER: Do not use connection strings for Azure destination delivery — use managed identity | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-EG-004 | **[recommended]** Enable diagnostic settings for Event Grid topic<br /><br />NEVER: Do not omit DeliveryFailures logs — they are critical for diagnosing event loss | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use SAS keys for Event Grid authentication
  **Instead**: Disable local auth and use Entra RBAC with managed identity
- **Don't**: Do not create event subscriptions without dead-letter configuration
  **Instead**: Always configure a dead-letter destination for undeliverable events

<details><summary>References</summary>

- [Event Grid documentation](https://learn.microsoft.com/azure/event-grid/overview)
- [Event Grid security](https://learn.microsoft.com/azure/event-grid/security-authentication)

</details>

---

## Event Hubs

**File**: `event-hubs.policy.yaml`
**Services**: event-hubs

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-EH-001 | **[required]** Deploy Event Hubs namespace with Standard or Premium SKU, TLS 1.2, and local auth disabled<br /><br />NEVER: Do not use Basic SKU — it lacks consumer groups, capture, and partitioned consumers<br />NEVER: Do not enable publicNetworkAccess — use private endpoints<br />NEVER: Do not enable local auth (SAS keys) — use Entra RBAC<br />NEVER: Do not allow TLS versions below 1.2 | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-EH-002 | **[required]** Create Event Hubs with appropriate partition count and message retention<br /><br />NEVER: Do not set partitionCount to 1 for production — it eliminates parallelism<br />NEVER: Do not use the $Default consumer group for production applications | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-EH-003 | **[required]** Create dedicated consumer groups for each consuming application<br /><br />NEVER: Do not use the $Default consumer group for production workloads<br />NEVER: Do not share consumer groups between different applications | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-EH-004 | **[recommended]** Enable Event Hubs Capture for cold-path analytics | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-EH-005 | **[recommended]** Enable geo-disaster recovery pairing for critical namespaces | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| AZ-EH-006 | **[recommended]** Use schema registry for event schema management and evolution | `cloud-architect`, `app-developer` |
| AZ-EH-007 | **[recommended]** Enable diagnostic settings for Event Hubs namespace<br /><br />NEVER: Do not omit RuntimeAuditLogs — they track authentication and authorization events | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use SAS keys for Event Hub authentication
  **Instead**: Disable local auth and use Entra RBAC with managed identity
- **Don't**: Do not share consumer groups between applications
  **Instead**: Create a dedicated consumer group per consuming application

<details><summary>References</summary>

- [Event Hubs documentation](https://learn.microsoft.com/azure/event-hubs/event-hubs-about)
- [Event Hubs security](https://learn.microsoft.com/azure/event-hubs/event-hubs-security-controls)
- [WAF: Event Hubs service guide](https://learn.microsoft.com/azure/well-architected/service-guides/event-hubs)
- [Event Hubs Capture](https://learn.microsoft.com/azure/event-hubs/event-hubs-capture-overview)
- [Event Hubs geo-disaster recovery](https://learn.microsoft.com/azure/event-hubs/event-hubs-geo-dr)

</details>

---

## Fabric

**File**: `fabric.policy.yaml`
**Services**: fabric

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-FAB-001 | **[required]** Deploy Microsoft Fabric capacity with managed identity and appropriate SKU sizing<br /><br />NEVER: Never over-provision Fabric capacity SKU — start with smallest SKU and scale up based on CU consumption<br />NEVER: Never grant capacity admin to broad groups — limit to dedicated administrators<br />NEVER: Never skip Fabric tenant settings configuration — data exfiltration and sharing controls are tenant-level<br />NEVER: Never hardcode admin UPNs — use variables for environment-specific configuration | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-FAB-002 | **[required]** Configure Fabric tenant settings for data exfiltration prevention and guest access control | `cloud-architect`, `security-reviewer` |
| AZ-FAB-003 | **[required]** Enable Fabric audit logging and route to Log Analytics | `cloud-architect`, `security-reviewer`, `monitoring-agent` |
| AZ-FAB-004 | **[recommended]** Configure auto-pause and auto-resume for cost optimization | `terraform-agent`, `bicep-agent`, `cloud-architect`, `cost-analyst` |
| AZ-FAB-005 | **[recommended]** Use managed private endpoints for secure data source connectivity | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not over-provision Fabric capacity
  **Instead**: Start with smallest SKU (F2 for dev, F64+ for production) and scale based on CU utilization
- **Don't**: Do not leave tenant settings at defaults
  **Instead**: Explicitly configure data export restrictions, guest access, and sharing controls

<details><summary>References</summary>

- [Microsoft Fabric documentation](https://learn.microsoft.com/fabric/get-started/microsoft-fabric-overview)
- [Fabric administration and governance](https://learn.microsoft.com/fabric/admin/admin-overview)

</details>

---

## Iot Hub

**File**: `iot-hub.policy.yaml`
**Services**: iot-hub

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-IOT-001 | **[required]** Deploy IoT Hub with Standard tier, managed identity, TLS 1.2, and public access disabled<br /><br />NEVER: Do not use Basic tier — it lacks cloud-to-device messaging, device twins, and routing<br />NEVER: Do not use Free tier for production<br />NEVER: Do not enable publicNetworkAccess — use private endpoints<br />NEVER: Do not enable local auth — use Entra RBAC for service operations<br />NEVER: Do not allow TLS versions below 1.2 | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-IOT-002 | **[required]** Use X.509 certificates or TPM attestation for device authentication<br /><br />NEVER: Do not use symmetric keys for production device fleets — they cannot be rotated individually<br />NEVER: Do not embed device connection strings in application code | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-IOT-003 | **[recommended]** Enable diagnostic settings for IoT Hub operations and device telemetry<br /><br />NEVER: Do not omit Connections logs — they are essential for device connectivity troubleshooting | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not expose IoT Hub to the public internet
  **Instead**: Disable public access and use private endpoints
- **Don't**: Do not use symmetric keys for large device fleets
  **Instead**: Use X.509 certificates with Device Provisioning Service

<details><summary>References</summary>

- [IoT Hub documentation](https://learn.microsoft.com/azure/iot-hub/iot-concepts-and-iot-hub)
- [IoT Hub security](https://learn.microsoft.com/azure/iot-hub/iot-hub-security-overview)

</details>

---

## Mysql Flexible

**File**: `mysql-flexible.policy.yaml`
**Services**: mysql-flexible

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-MYSQL-001 | **[required]** Deploy MySQL Flexible Server with Microsoft Entra authentication and TLS 1.2 enforcement<br /><br />NEVER: Do not enable publicNetworkAccess — use VNet integration or private endpoints<br />NEVER: Do not hardcode administratorLoginPassword in templates — use Key Vault references<br />NEVER: Do not use Burstable tier for production workloads with HA requirements | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-MYSQL-002 | **[required]** Enforce TLS 1.2 via server configuration parameters<br /><br />NEVER: Do not allow TLS 1.0 or 1.1 — they have known vulnerabilities<br />NEVER: Do not set require_secure_transport to OFF | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-MYSQL-003 | **[required]** Enable audit logging for MySQL Flexible Server<br /><br />NEVER: Do not disable audit logging in production | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-MYSQL-004 | **[recommended]** Enable zone-redundant high availability for production<br /><br />NEVER: Do not use SameZone HA mode for production — it does not protect against zone failures | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not expose MySQL to the public internet
  **Instead**: Use VNet integration with delegated subnet or private endpoints
- **Don't**: Do not store database passwords in plain text
  **Instead**: Use Key Vault references for administratorLoginPassword

<details><summary>References</summary>

- [MySQL Flexible Server documentation](https://learn.microsoft.com/azure/mysql/flexible-server/overview)
- [MySQL Flexible Server networking](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-networking)

</details>

---

## Postgresql Flexible

**File**: `postgresql-flexible.policy.yaml`
**Services**: postgresql-flexible

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-PG-001 | **[required]** Deploy PostgreSQL Flexible Server with Microsoft Entra authentication, VNet integration, and TLS 1.2<br /><br />NEVER: Do not enable publicNetworkAccess — use VNet integration or private endpoints<br />NEVER: Do not hardcode administratorLoginPassword in templates — use Key Vault references<br />NEVER: Do not use passwordAuth Enabled when Entra auth is available<br />NEVER: Do not use Burstable tier for production workloads requiring HA | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-PG-002 | **[required]** Configure Entra admin for PostgreSQL Flexible Server<br /><br />NEVER: Do not use individual user accounts as Entra admin — use a security group | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-PG-003 | **[required]** Enable diagnostic settings for PostgreSQL audit and slow query logs<br /><br />NEVER: Do not disable PostgreSQLLogs in production | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-PG-004 | **[recommended]** Enable zone-redundant high availability for production databases<br /><br />NEVER: Do not use SameZone HA for production — it does not protect against zone failures | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not expose PostgreSQL to the public internet
  **Instead**: Use VNet integration with delegated subnet or private endpoints
- **Don't**: Do not use password authentication when Entra auth is available
  **Instead**: Set passwordAuth to Disabled and use Entra authentication

<details><summary>References</summary>

- [PostgreSQL Flexible Server documentation](https://learn.microsoft.com/azure/postgresql/flexible-server/overview)
- [Entra authentication for PostgreSQL](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-azure-ad-authentication)

</details>

---

## Recovery Services

**File**: `recovery-services.policy.yaml`
**Services**: recovery-services

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-RSV-001 | **[required]** Deploy Recovery Services vault with geo-redundant storage, soft delete, and immutability<br /><br />NEVER: Do not disable soft delete — backup data cannot be recovered after deletion<br />NEVER: Do not disable enhanced security (MUA) — it protects against unauthorized backup modifications<br />NEVER: Do not enable publicNetworkAccess — use private endpoints<br />NEVER: Do not set immutability to Disabled without explicit business justification | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-RSV-002 | **[required]** Configure storage replication as geo-redundant before protecting any items<br /><br />NEVER: Do not use LocallyRedundant for production — data loss on regional failure<br />NEVER: Do not register backup items before setting storage replication — it cannot be changed later | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-RSV-003 | **[required]** Create backup policies with daily backups and appropriate retention tiers<br /><br />NEVER: Do not set daily retention below 7 days for production<br />NEVER: Do not skip weekly or monthly retention for compliance-regulated workloads | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-RSV-004 | **[recommended]** Create private endpoint for Recovery Services vault<br /><br />NEVER: Do not skip DNS zone configuration — backup operations require multiple DNS zones | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-RSV-005 | **[recommended]** Enable diagnostic settings for Recovery Services vault<br /><br />NEVER: Do not omit AddonAzureBackupJobs logs — they are essential for monitoring backup success rates | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use locally redundant storage for production Recovery Services vaults
  **Instead**: Use GeoRedundant storage and enable cross-region restore
- **Don't**: Do not disable soft delete or enhanced security
  **Instead**: Keep both enabled for ransomware protection and accidental deletion recovery

<details><summary>References</summary>

- [Recovery Services vault documentation](https://learn.microsoft.com/azure/backup/backup-azure-recovery-services-vault-overview)
- [Recovery Services vault security](https://learn.microsoft.com/azure/backup/security-overview)

</details>

---

## Redis Cache

**File**: `redis-cache.policy.yaml`
**Services**: redis-cache

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-RED-001 | **[required]** Deploy Azure Cache for Redis with Premium or Enterprise SKU, TLS 1.2, and public access disabled<br /><br />NEVER: Do not use Basic or Standard SKU for production — they lack clustering, persistence, and VNet support<br />NEVER: Do not enable the non-SSL port (6379) — all connections must use TLS<br />NEVER: Do not enable publicNetworkAccess — use private endpoints<br />NEVER: Do not allow TLS versions below 1.2<br />NEVER: Do not use access keys for application authentication when Microsoft Entra is available<br />NEVER: When Microsoft Entra (AAD) auth is enabled, accessKeys are NOT available. NEVER output or reference redis access keys or connection strings.<br />NEVER: NEVER use Microsoft.Authorization/roleAssignments for Redis data-plane access — use Microsoft.Cache/redis/accessPolicyAssignments instead | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-RED-002 | **[required]** Disable the non-SSL port and enforce TLS 1.2 for all connections<br /><br />NEVER: Do not set enableNonSslPort to true<br />NEVER: Do not set minimumTlsVersion below 1.2 | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-RED-003 | **[recommended]** Use Microsoft Entra authentication instead of access keys<br /><br />NEVER: Do not distribute Redis access keys to applications — use Entra authentication<br />NEVER: NEVER use Microsoft.Authorization/roleAssignments for Redis data-plane access — use Microsoft.Cache/redis/accessPolicyAssignments instead | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-RED-004 | **[recommended]** Enable diagnostic settings for Redis cache metrics and connection logs<br /><br />NEVER: Do not omit AllMetrics — cache hit ratio and memory usage are critical for performance tuning | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use Basic or Standard SKU for production workloads
  **Instead**: Use Premium or Enterprise SKU for clustering, persistence, and VNet support
- **Don't**: Do not enable the non-SSL port
  **Instead**: Set enableNonSslPort: false and enforce TLS 1.2

<details><summary>References</summary>

- [Azure Cache for Redis documentation](https://learn.microsoft.com/azure/azure-cache-for-redis/cache-overview)
- [Redis security best practices](https://learn.microsoft.com/azure/azure-cache-for-redis/cache-best-practices-security)

</details>

---

## Service Bus

**File**: `service-bus.policy.yaml`
**Services**: service-bus

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-SB-001 | **[required]** Deploy Service Bus namespace with Premium SKU, TLS 1.2, local auth disabled, and public access off<br /><br />NEVER: Do not use Basic or Standard SKU for production — they lack VNet integration, zone redundancy, and message sessions<br />NEVER: Do not enable publicNetworkAccess — use private endpoints<br />NEVER: Do not enable local auth (SAS keys) — use Entra RBAC<br />NEVER: Do not allow TLS versions below 1.2<br />NEVER: When disableLocalAuth = true, SAS keys and connection strings are NOT available. NEVER output primaryConnectionString or use listKeys.<br />NEVER: NEVER use 'Service Bus Contributor' for data access — use Data Sender/Receiver roles | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-SB-002 | **[required]** Create queues and topics with dead-letter and duplicate detection enabled<br /><br />NEVER: Do not set maxDeliveryCount to 1 — transient failures will immediately dead-letter messages<br />NEVER: Do not disable deadLetteringOnMessageExpiration — expired messages will be silently lost | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-SB-003 | **[required]** Create topic subscriptions with dead-letter and appropriate filters<br /><br />NEVER: Do not disable deadLetteringOnFilterEvaluationExceptions — filter errors will silently drop messages | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-SB-004 | **[recommended]** Enable diagnostic settings for Service Bus namespace<br /><br />NEVER: Do not omit RuntimeAuditLogs — they track authentication and authorization events | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use SAS keys for Service Bus authentication
  **Instead**: Disable local auth and use Entra RBAC with managed identity
- **Don't**: Do not use Basic or Standard SKU for production
  **Instead**: Use Premium SKU for VNet integration, zone redundancy, and message sessions

<details><summary>References</summary>

- [Service Bus documentation](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-messaging-overview)
- [Service Bus Premium tier](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-premium-messaging)

</details>

---

## Stream Analytics

**File**: `stream-analytics.policy.yaml`
**Services**: stream-analytics

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-ASA-001 | **[required]** Deploy Stream Analytics job with Standard SKU, managed identity, and secure networking<br /><br />NEVER: Do not use connection strings with account keys — use managed identity authentication<br />NEVER: Do not set outputErrorPolicy to Drop in production — errors should halt processing for investigation<br />NEVER: Do not use compatibility level below 1.2 | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ASA-002 | **[required]** Use managed identity for all input and output connections<br /><br />NEVER: Do not use ConnectionString authentication mode — use Msi<br />NEVER: Do not store Event Hub or Service Bus connection strings in job configuration | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-ASA-003 | **[recommended]** Deploy Stream Analytics in a dedicated cluster for VNet isolation<br /><br />NEVER: Do not set capacity below 36 SUs — minimum for dedicated cluster | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ASA-004 | **[recommended]** Enable diagnostic settings for Stream Analytics job metrics and logs<br /><br />NEVER: Do not omit Execution logs — they track runtime errors and processing issues | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use connection strings for input/output authentication
  **Instead**: Use managed identity (authenticationMode: Msi) for all data connections
- **Don't**: Do not set outputErrorPolicy to Drop without explicit error handling
  **Instead**: Use Stop policy and configure alerts on error metrics

<details><summary>References</summary>

- [Stream Analytics documentation](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-introduction)
- [Stream Analytics managed identity](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-managed-identities-overview)

</details>

---

## Synapse Workspace

**File**: `synapse-workspace.policy.yaml`
**Services**: synapse-workspace

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-SYN-001 | **[required]** Deploy Synapse Workspace with managed VNet, managed identity, and public access disabled<br /><br />NEVER: Do not enable publicNetworkAccess — use private endpoints<br />NEVER: Do not disable preventDataExfiltration — it allows data to leave the managed VNet<br />NEVER: Do not hardcode sqlAdministratorLoginPassword in templates — use Key Vault references<br />NEVER: Do not skip managed VNet configuration — pipelines and Spark will use public internet | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-SYN-002 | **[required]** Configure Entra-only authentication for Synapse SQL pools<br /><br />NEVER: Do not use SQL authentication in production — use Entra-only auth | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-SYN-003 | **[required]** Create private endpoints for all Synapse endpoints (SQL, SqlOnDemand, Dev)<br /><br />NEVER: Do not skip any of the three private endpoints — partial coverage leaves endpoints exposed | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-SYN-004 | **[recommended]** Enable diagnostic settings for Synapse workspace audit logs<br /><br />NEVER: Do not skip SynapseRbacOperations logs — they track permission changes | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not deploy Synapse without managed virtual network
  **Instead**: Enable managedVirtualNetwork to isolate Spark and pipeline traffic
- **Don't**: Do not use SQL authentication for Synapse SQL pools
  **Instead**: Enable Entra-only authentication via azureADOnlyAuthentications

<details><summary>References</summary>

- [Synapse Analytics security](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-vnet)
- [Synapse private endpoints](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-private-endpoints)

</details>

---
