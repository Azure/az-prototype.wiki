# Azure Data Services Policies

**16 services, 80 rules**

---

## Azure Sql

**File**: `azure-sql.policy.yaml`
**Services**: sql-database

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| SQL-001 | required | Create SQL Server with AAD-only authentication via separate child resources |
| SQL-002 | required | Create SQL Database with appropriate SKU and settings |
| SQL-003 | required | Enable Transparent Data Encryption (TDE) on every database |
| SQL-004 | required | Enable Advanced Threat Protection on the SQL Server |
| SQL-005 | required | Disable public network access and enforce TLS 1.2 minimum |
| SQL-006 | required | Enable diagnostic settings to Log Analytics workspace |
| SQL-007 | recommended | Use serverless tier (GP_S_Gen5) for POC and dev/test workloads |
| SQL-008 | required | Enable SQL Database auditing on the logical server |
| SQL-009 | recommended | Enable SQL Vulnerability Assessment on the SQL Server |
| SQL-010 | recommended | Configure zone redundancy for Business Critical or Premium tier databases |
| SQL-011 | recommended | Use failover groups for automatic geo-failover of critical databases |

**SQL-001 Prohibitions:**
- NEVER put administrators or azureADOnlyAuthentications inline in the server body — they MUST be separate child resources
- NEVER set administratorLogin or administratorLoginPassword on the server — these enable SQL auth
- NEVER use SQL DB Contributor role for data access — use T-SQL contained users (CREATE USER [app-identity] FROM EXTERNAL PROVIDER)
- NEVER use uuid() for role assignment names — use uuidv5() with deterministic seeds derived from resource IDs

**SQL-005 Prohibitions:**
- NEVER set publicNetworkAccess to Enabled
- NEVER create firewall rules allowing 0.0.0.0-255.255.255.255
- NEVER set minimalTlsVersion below 1.2

**SQL-010 Prohibitions:**
- NEVER disable zone redundancy on Business Critical tier databases in production

### Anti-Patterns

- **Don't**: Do not use SQL authentication with username/password
  **Instead**: Use Microsoft Entra (Azure AD) authentication with managed identity
- **Don't**: Do not set firewall rule 0.0.0.0-255.255.255.255
  **Instead**: Use private endpoints for all connectivity
- **Don't**: Do not put administrators inline in the server body
  **Instead**: Create Microsoft.Sql/servers/administrators and Microsoft.Sql/servers/azureADOnlyAuthentications as separate child resources
- **Don't**: Do not use SQL DB Contributor role for application data access
  **Instead**: Use T-SQL contained users: CREATE USER [app-identity] FROM EXTERNAL PROVIDER

### References

- [SQL Database security best practices](https://learn.microsoft.com/azure/azure-sql/database/security-best-practice)
- [Azure SQL private endpoints](https://learn.microsoft.com/azure/azure-sql/database/private-endpoint-overview)
- [AAD-only authentication](https://learn.microsoft.com/azure/azure-sql/database/authentication-azure-ad-only-authentication)
- [WAF: Azure SQL Database service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-sql-database)
- [SQL Database auditing](https://learn.microsoft.com/azure/azure-sql/database/auditing-overview)
- [SQL vulnerability assessment](https://learn.microsoft.com/azure/azure-sql/database/sql-vulnerability-assessment)
- [SQL Database failover groups](https://learn.microsoft.com/azure/azure-sql/database/auto-failover-group-overview)

---

## Backup Vault

**File**: `backup-vault.policy.yaml`
**Services**: backup-vault

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| BKV-001 | required | Deploy Backup Vault with geo-redundant storage, immutability, and soft delete enabled |
| BKV-002 | required | Create backup policies with appropriate retention and schedule |
| BKV-003 | recommended | Enable diagnostic settings for Backup Vault operations |

**BKV-001 Prohibitions:**
- Do not use LocallyRedundant storage for production backups — data loss on regional failure
- Do not disable soft delete — backups cannot be recovered after accidental deletion
- Do not set immutability state to Disabled without explicit business justification

**BKV-002 Prohibitions:**
- Do not set retention below 7 days for production backups
- Do not use full backup type when incremental is available — it wastes storage

**BKV-003 Prohibitions:**
- Do not omit AddonAzureBackupJobs logs — they track backup success and failure

### Anti-Patterns

- **Don't**: Do not use locally redundant storage for production backup vaults
  **Instead**: Use GeoRedundant storage for cross-region protection
- **Don't**: Do not disable soft delete on backup vaults
  **Instead**: Keep soft delete enabled with at least 14 days retention

### References

- [Backup Vault documentation](https://learn.microsoft.com/azure/backup/backup-vault-overview)
- [Backup Vault immutability](https://learn.microsoft.com/azure/backup/backup-azure-immutable-vault-concept)

---

## Cosmos Db

**File**: `cosmos-db.policy.yaml`
**Services**: cosmos-db

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| CDB-001 | required | Create Cosmos DB account with Entra RBAC and local auth disabled |
| CDB-002 | recommended | Do not use Strong consistency for POC workloads |
| CDB-003 | recommended | Use autoscale throughput for variable workloads or serverless for POC |
| CDB-004 | recommended | Design partition keys based on query patterns, not just cardinality |
| CDB-005 | recommended | Enable continuous backup for point-in-time restore |
| CDB-006 | recommended | Configure availability zone support on the Cosmos DB account |
| CDB-007 | recommended | Enable Microsoft Defender for Cosmos DB |
| CDB-008 | recommended | Configure multi-region replication for critical workloads |
| CDB-009 | recommended | Implement TTL (time-to-live) on containers with transient data |
| CDB-010 | required | Enable diagnostic settings to Log Analytics workspace |

**CDB-001 Prohibitions:**
- NEVER set disableLocalAuth to false — all access must use Entra RBAC
- NEVER use account-level keys (listKeys) for application access
- NEVER use Strong consistency for POC workloads — use Session or Eventual
- NEVER set publicNetworkAccess to Enabled

**CDB-005 Prohibitions:**
- NEVER use Periodic backup for production workloads when Continuous is available — it provides inferior RPO

### Anti-Patterns

- **Don't**: Do not use account-level keys for application access
  **Instead**: Use Microsoft Entra RBAC with managed identity and Cosmos DB Built-in Data Contributor role
- **Don't**: Do not use unlimited containers without TTL policy
  **Instead**: Set TTL on containers with transient data
- **Don't**: Do not use Strong consistency unless explicitly justified
  **Instead**: Use Session consistency for most workloads

### References

- [Cosmos DB security baseline](https://learn.microsoft.com/azure/cosmos-db/security-baseline)
- [Cosmos DB RBAC](https://learn.microsoft.com/azure/cosmos-db/how-to-setup-rbac)
- [Cosmos DB private endpoints](https://learn.microsoft.com/azure/cosmos-db/how-to-configure-private-endpoints)
- [WAF: Cosmos DB service guide](https://learn.microsoft.com/azure/well-architected/service-guides/cosmos-db)
- [Cosmos DB continuous backup](https://learn.microsoft.com/azure/cosmos-db/continuous-backup-restore-introduction)
- [Cosmos DB availability zones](https://learn.microsoft.com/azure/reliability/reliability-cosmos-db-nosql)

---

## Data Factory

**File**: `data-factory.policy.yaml`
**Services**: data-factory

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| ADF-001 | required | Deploy Data Factory with managed identity, managed VNet integration, and public access disabled |
| ADF-002 | required | Configure managed virtual network for integration runtime |
| ADF-003 | required | Use Key Vault linked service for all secrets and connection strings |
| ADF-004 | recommended | Enable diagnostic settings for pipeline runs and activity logs |

**ADF-001 Prohibitions:**
- Do not enable publicNetworkAccess — use private endpoints
- Do not store credentials in linked services — use managed identity or Key Vault references
- Do not use self-hosted IR when managed VNet IR is sufficient

**ADF-002 Prohibitions:**
- Do not use the default Azure IR without managed VNet — data traffic flows over public internet

**ADF-003 Prohibitions:**
- Do not store passwords or connection strings directly in linked service definitions
- Do not grant Key Vault Administrator to ADF — use least-privilege Secrets User role

**ADF-004 Prohibitions:**
- Do not omit PipelineRuns and ActivityRuns logs — they are essential for debugging ETL failures

### Anti-Patterns

- **Don't**: Do not store credentials in Data Factory linked service definitions
  **Instead**: Use Key Vault linked service with managed identity for all secrets
- **Don't**: Do not use the public Azure IR for production data movement
  **Instead**: Configure managed virtual network integration runtime

### References

- [Data Factory documentation](https://learn.microsoft.com/azure/data-factory/introduction)
- [Data Factory managed virtual network](https://learn.microsoft.com/azure/data-factory/managed-virtual-network-private-endpoint)

---

## Databricks

**File**: `databricks.policy.yaml`
**Services**: databricks

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| DBR-001 | required | Deploy Databricks workspace with Premium SKU, VNet injection, and public access disabled |
| DBR-002 | required | Create two dedicated subnets delegated to Databricks with required NSG rules |
| DBR-003 | recommended | Create private endpoints for workspace UI/API and browser authentication |
| DBR-004 | recommended | Enable diagnostic settings for Databricks workspace |

**DBR-001 Prohibitions:**
- Do not use Standard SKU — it lacks RBAC, audit logging, and CMK support
- Do not enable publicNetworkAccess — use private endpoints for workspace access
- Do not set enableNoPublicIp to false — cluster nodes should not have public IPs
- Do not deploy Databricks without VNet injection

**DBR-002 Prohibitions:**
- Do not share Databricks subnets with other resources
- Do not use subnets smaller than /26 — Databricks needs IP space for cluster nodes

**DBR-003 Prohibitions:**
- Do not skip the browser_authentication private endpoint — web UI access requires it

**DBR-004 Prohibitions:**
- Do not omit accounts logs — they track authentication and authorization events

### Anti-Patterns

- **Don't**: Do not deploy Databricks without VNet injection
  **Instead**: Use customVirtualNetworkId parameter with dedicated subnets
- **Don't**: Do not use Standard SKU for production
  **Instead**: Use Premium SKU for RBAC, audit logging, and CMK support

### References

- [Databricks VNet injection](https://learn.microsoft.com/azure/databricks/administration-guide/cloud-configurations/azure/vnet-inject)
- [Databricks security best practices](https://learn.microsoft.com/azure/databricks/security/best-practices)

---

## Event Grid

**File**: `event-grid.policy.yaml`
**Services**: event-grid

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| EG-001 | required | Deploy Event Grid topic with managed identity, TLS 1.2, local auth disabled, and public access off |
| EG-002 | required | Configure event subscriptions with dead-letter destination and retry policy |
| EG-003 | recommended | Use managed identity for event delivery to Azure destinations |
| EG-004 | recommended | Enable diagnostic settings for Event Grid topic |

**EG-001 Prohibitions:**
- Do not enable publicNetworkAccess — use private endpoints
- Do not enable local auth (SAS keys) — use Entra RBAC
- Do not allow TLS versions below 1.2

**EG-002 Prohibitions:**
- Do not create event subscriptions without a dead-letter destination
- Do not set maxDeliveryAttempts to 1 — transient failures will immediately discard events
- Do not hardcode webhook URLs with embedded credentials

**EG-003 Prohibitions:**
- Do not use connection strings for Azure destination delivery — use managed identity

**EG-004 Prohibitions:**
- Do not omit DeliveryFailures logs — they are critical for diagnosing event loss

### Anti-Patterns

- **Don't**: Do not use SAS keys for Event Grid authentication
  **Instead**: Disable local auth and use Entra RBAC with managed identity
- **Don't**: Do not create event subscriptions without dead-letter configuration
  **Instead**: Always configure a dead-letter destination for undeliverable events

### References

- [Event Grid documentation](https://learn.microsoft.com/azure/event-grid/overview)
- [Event Grid security](https://learn.microsoft.com/azure/event-grid/security-authentication)

---

## Event Hubs

**File**: `event-hubs.policy.yaml`
**Services**: event-hubs

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| EH-001 | required | Deploy Event Hubs namespace with Standard or Premium SKU, TLS 1.2, and local auth disabled |
| EH-002 | required | Create Event Hubs with appropriate partition count and message retention |
| EH-003 | required | Create dedicated consumer groups for each consuming application |
| EH-004 | recommended | Enable Event Hubs Capture for cold-path analytics |
| EH-005 | recommended | Enable geo-disaster recovery pairing for critical namespaces |
| EH-006 | recommended | Use schema registry for event schema management and evolution |
| EH-007 | recommended | Enable diagnostic settings for Event Hubs namespace |

**EH-001 Prohibitions:**
- Do not use Basic SKU — it lacks consumer groups, capture, and partitioned consumers
- Do not enable publicNetworkAccess — use private endpoints
- Do not enable local auth (SAS keys) — use Entra RBAC
- Do not allow TLS versions below 1.2

**EH-002 Prohibitions:**
- Do not set partitionCount to 1 for production — it eliminates parallelism
- Do not use the $Default consumer group for production applications

**EH-003 Prohibitions:**
- Do not use the $Default consumer group for production workloads
- Do not share consumer groups between different applications

**EH-007 Prohibitions:**
- Do not omit RuntimeAuditLogs — they track authentication and authorization events

### Anti-Patterns

- **Don't**: Do not use SAS keys for Event Hub authentication
  **Instead**: Disable local auth and use Entra RBAC with managed identity
- **Don't**: Do not share consumer groups between applications
  **Instead**: Create a dedicated consumer group per consuming application

### References

- [Event Hubs documentation](https://learn.microsoft.com/azure/event-hubs/event-hubs-about)
- [Event Hubs security](https://learn.microsoft.com/azure/event-hubs/event-hubs-security-controls)
- [WAF: Event Hubs service guide](https://learn.microsoft.com/azure/well-architected/service-guides/event-hubs)
- [Event Hubs Capture](https://learn.microsoft.com/azure/event-hubs/event-hubs-capture-overview)
- [Event Hubs geo-disaster recovery](https://learn.microsoft.com/azure/event-hubs/event-hubs-geo-dr)

---

## Fabric

**File**: `fabric.policy.yaml`
**Services**: fabric

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| FAB-001 | required | Deploy Microsoft Fabric capacity with managed identity and appropriate SKU sizing |
| FAB-002 | required | Configure Fabric tenant settings for data exfiltration prevention and guest access control |
| FAB-003 | required | Enable Fabric audit logging and route to Log Analytics |
| FAB-004 | recommended | Configure auto-pause and auto-resume for cost optimization |
| FAB-005 | recommended | Use managed private endpoints for secure data source connectivity |

**FAB-001 Prohibitions:**
- Never over-provision Fabric capacity SKU — start with smallest SKU and scale up based on CU consumption
- Never grant capacity admin to broad groups — limit to dedicated administrators
- Never skip Fabric tenant settings configuration — data exfiltration and sharing controls are tenant-level
- Never hardcode admin UPNs — use variables for environment-specific configuration

### Anti-Patterns

- **Don't**: Do not over-provision Fabric capacity
  **Instead**: Start with smallest SKU (F2 for dev, F64+ for production) and scale based on CU utilization
- **Don't**: Do not leave tenant settings at defaults
  **Instead**: Explicitly configure data export restrictions, guest access, and sharing controls

### References

- [Microsoft Fabric documentation](https://learn.microsoft.com/fabric/get-started/microsoft-fabric-overview)
- [Fabric administration and governance](https://learn.microsoft.com/fabric/admin/admin-overview)

---

## Iot Hub

**File**: `iot-hub.policy.yaml`
**Services**: iot-hub

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| IOT-001 | required | Deploy IoT Hub with Standard tier, managed identity, TLS 1.2, and public access disabled |
| IOT-002 | required | Use X.509 certificates or TPM attestation for device authentication |
| IOT-003 | recommended | Enable diagnostic settings for IoT Hub operations and device telemetry |

**IOT-001 Prohibitions:**
- Do not use Basic tier — it lacks cloud-to-device messaging, device twins, and routing
- Do not use Free tier for production
- Do not enable publicNetworkAccess — use private endpoints
- Do not enable local auth — use Entra RBAC for service operations
- Do not allow TLS versions below 1.2

**IOT-002 Prohibitions:**
- Do not use symmetric keys for production device fleets — they cannot be rotated individually
- Do not embed device connection strings in application code

**IOT-003 Prohibitions:**
- Do not omit Connections logs — they are essential for device connectivity troubleshooting

### Anti-Patterns

- **Don't**: Do not expose IoT Hub to the public internet
  **Instead**: Disable public access and use private endpoints
- **Don't**: Do not use symmetric keys for large device fleets
  **Instead**: Use X.509 certificates with Device Provisioning Service

### References

- [IoT Hub documentation](https://learn.microsoft.com/azure/iot-hub/iot-concepts-and-iot-hub)
- [IoT Hub security](https://learn.microsoft.com/azure/iot-hub/iot-hub-security-overview)

---

## Mysql Flexible

**File**: `mysql-flexible.policy.yaml`
**Services**: mysql-flexible

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| MYSQL-001 | required | Deploy MySQL Flexible Server with Microsoft Entra authentication and TLS 1.2 enforcement |
| MYSQL-002 | required | Enforce TLS 1.2 via server configuration parameters |
| MYSQL-003 | required | Enable audit logging for MySQL Flexible Server |
| MYSQL-004 | recommended | Enable zone-redundant high availability for production |

**MYSQL-001 Prohibitions:**
- Do not enable publicNetworkAccess — use VNet integration or private endpoints
- Do not hardcode administratorLoginPassword in templates — use Key Vault references
- Do not use Burstable tier for production workloads with HA requirements

**MYSQL-002 Prohibitions:**
- Do not allow TLS 1.0 or 1.1 — they have known vulnerabilities
- Do not set require_secure_transport to OFF

**MYSQL-003 Prohibitions:**
- Do not disable audit logging in production

**MYSQL-004 Prohibitions:**
- Do not use SameZone HA mode for production — it does not protect against zone failures

### Anti-Patterns

- **Don't**: Do not expose MySQL to the public internet
  **Instead**: Use VNet integration with delegated subnet or private endpoints
- **Don't**: Do not store database passwords in plain text
  **Instead**: Use Key Vault references for administratorLoginPassword

### References

- [MySQL Flexible Server documentation](https://learn.microsoft.com/azure/mysql/flexible-server/overview)
- [MySQL Flexible Server networking](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-networking)

---

## Postgresql Flexible

**File**: `postgresql-flexible.policy.yaml`
**Services**: postgresql-flexible

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| PG-001 | required | Deploy PostgreSQL Flexible Server with Microsoft Entra authentication, VNet integration, and TLS 1.2 |
| PG-002 | required | Configure Entra admin for PostgreSQL Flexible Server |
| PG-003 | required | Enable diagnostic settings for PostgreSQL audit and slow query logs |
| PG-004 | recommended | Enable zone-redundant high availability for production databases |

**PG-001 Prohibitions:**
- Do not enable publicNetworkAccess — use VNet integration or private endpoints
- Do not hardcode administratorLoginPassword in templates — use Key Vault references
- Do not use passwordAuth Enabled when Entra auth is available
- Do not use Burstable tier for production workloads requiring HA

**PG-002 Prohibitions:**
- Do not use individual user accounts as Entra admin — use a security group

**PG-003 Prohibitions:**
- Do not disable PostgreSQLLogs in production

**PG-004 Prohibitions:**
- Do not use SameZone HA for production — it does not protect against zone failures

### Anti-Patterns

- **Don't**: Do not expose PostgreSQL to the public internet
  **Instead**: Use VNet integration with delegated subnet or private endpoints
- **Don't**: Do not use password authentication when Entra auth is available
  **Instead**: Set passwordAuth to Disabled and use Entra authentication

### References

- [PostgreSQL Flexible Server documentation](https://learn.microsoft.com/azure/postgresql/flexible-server/overview)
- [Entra authentication for PostgreSQL](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-azure-ad-authentication)

---

## Recovery Services

**File**: `recovery-services.policy.yaml`
**Services**: recovery-services

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| RSV-001 | required | Deploy Recovery Services vault with geo-redundant storage, soft delete, and immutability |
| RSV-002 | required | Configure storage replication as geo-redundant before protecting any items |
| RSV-003 | required | Create backup policies with daily backups and appropriate retention tiers |
| RSV-004 | recommended | Create private endpoint for Recovery Services vault |
| RSV-005 | recommended | Enable diagnostic settings for Recovery Services vault |

**RSV-001 Prohibitions:**
- Do not disable soft delete — backup data cannot be recovered after deletion
- Do not disable enhanced security (MUA) — it protects against unauthorized backup modifications
- Do not enable publicNetworkAccess — use private endpoints
- Do not set immutability to Disabled without explicit business justification

**RSV-002 Prohibitions:**
- Do not use LocallyRedundant for production — data loss on regional failure
- Do not register backup items before setting storage replication — it cannot be changed later

**RSV-003 Prohibitions:**
- Do not set daily retention below 7 days for production
- Do not skip weekly or monthly retention for compliance-regulated workloads

**RSV-004 Prohibitions:**
- Do not skip DNS zone configuration — backup operations require multiple DNS zones

**RSV-005 Prohibitions:**
- Do not omit AddonAzureBackupJobs logs — they are essential for monitoring backup success rates

### Anti-Patterns

- **Don't**: Do not use locally redundant storage for production Recovery Services vaults
  **Instead**: Use GeoRedundant storage and enable cross-region restore
- **Don't**: Do not disable soft delete or enhanced security
  **Instead**: Keep both enabled for ransomware protection and accidental deletion recovery

### References

- [Recovery Services vault documentation](https://learn.microsoft.com/azure/backup/backup-azure-recovery-services-vault-overview)
- [Recovery Services vault security](https://learn.microsoft.com/azure/backup/security-overview)

---

## Redis Cache

**File**: `redis-cache.policy.yaml`
**Services**: redis-cache

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| RED-001 | required | Deploy Azure Cache for Redis with Premium or Enterprise SKU, TLS 1.2, and public access disabled |
| RED-002 | required | Disable the non-SSL port and enforce TLS 1.2 for all connections |
| RED-003 | recommended | Use Microsoft Entra authentication instead of access keys |
| RED-004 | recommended | Enable diagnostic settings for Redis cache metrics and connection logs |

**RED-001 Prohibitions:**
- Do not use Basic or Standard SKU for production — they lack clustering, persistence, and VNet support
- Do not enable the non-SSL port (6379) — all connections must use TLS
- Do not enable publicNetworkAccess — use private endpoints
- Do not allow TLS versions below 1.2
- Do not use access keys for application authentication when Microsoft Entra is available
- When Microsoft Entra (AAD) auth is enabled, accessKeys are NOT available. NEVER output or reference redis access keys or connection strings.
- NEVER use Microsoft.Authorization/roleAssignments for Redis data-plane access — use Microsoft.Cache/redis/accessPolicyAssignments instead

**RED-002 Prohibitions:**
- Do not set enableNonSslPort to true
- Do not set minimumTlsVersion below 1.2

**RED-003 Prohibitions:**
- Do not distribute Redis access keys to applications — use Entra authentication
- NEVER use Microsoft.Authorization/roleAssignments for Redis data-plane access — use Microsoft.Cache/redis/accessPolicyAssignments instead

**RED-004 Prohibitions:**
- Do not omit AllMetrics — cache hit ratio and memory usage are critical for performance tuning

### Anti-Patterns

- **Don't**: Do not use Basic or Standard SKU for production workloads
  **Instead**: Use Premium or Enterprise SKU for clustering, persistence, and VNet support
- **Don't**: Do not enable the non-SSL port
  **Instead**: Set enableNonSslPort: false and enforce TLS 1.2

### References

- [Azure Cache for Redis documentation](https://learn.microsoft.com/azure/azure-cache-for-redis/cache-overview)
- [Redis security best practices](https://learn.microsoft.com/azure/azure-cache-for-redis/cache-best-practices-security)

---

## Service Bus

**File**: `service-bus.policy.yaml`
**Services**: service-bus

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| SB-001 | required | Deploy Service Bus namespace with Premium SKU, TLS 1.2, local auth disabled, and public access off |
| SB-002 | required | Create queues and topics with dead-letter and duplicate detection enabled |
| SB-003 | required | Create topic subscriptions with dead-letter and appropriate filters |
| SB-004 | recommended | Enable diagnostic settings for Service Bus namespace |

**SB-001 Prohibitions:**
- Do not use Basic or Standard SKU for production — they lack VNet integration, zone redundancy, and message sessions
- Do not enable publicNetworkAccess — use private endpoints
- Do not enable local auth (SAS keys) — use Entra RBAC
- Do not allow TLS versions below 1.2
- When disableLocalAuth = true, SAS keys and connection strings are NOT available. NEVER output primaryConnectionString or use listKeys.
- NEVER use 'Service Bus Contributor' for data access — use Data Sender/Receiver roles

**SB-002 Prohibitions:**
- Do not set maxDeliveryCount to 1 — transient failures will immediately dead-letter messages
- Do not disable deadLetteringOnMessageExpiration — expired messages will be silently lost

**SB-003 Prohibitions:**
- Do not disable deadLetteringOnFilterEvaluationExceptions — filter errors will silently drop messages

**SB-004 Prohibitions:**
- Do not omit RuntimeAuditLogs — they track authentication and authorization events

### Anti-Patterns

- **Don't**: Do not use SAS keys for Service Bus authentication
  **Instead**: Disable local auth and use Entra RBAC with managed identity
- **Don't**: Do not use Basic or Standard SKU for production
  **Instead**: Use Premium SKU for VNet integration, zone redundancy, and message sessions

### References

- [Service Bus documentation](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-messaging-overview)
- [Service Bus Premium tier](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-premium-messaging)

---

## Stream Analytics

**File**: `stream-analytics.policy.yaml`
**Services**: stream-analytics

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| ASA-001 | required | Deploy Stream Analytics job with Standard SKU, managed identity, and secure networking |
| ASA-002 | required | Use managed identity for all input and output connections |
| ASA-003 | recommended | Deploy Stream Analytics in a dedicated cluster for VNet isolation |
| ASA-004 | recommended | Enable diagnostic settings for Stream Analytics job metrics and logs |

**ASA-001 Prohibitions:**
- Do not use connection strings with account keys — use managed identity authentication
- Do not set outputErrorPolicy to Drop in production — errors should halt processing for investigation
- Do not use compatibility level below 1.2

**ASA-002 Prohibitions:**
- Do not use ConnectionString authentication mode — use Msi
- Do not store Event Hub or Service Bus connection strings in job configuration

**ASA-003 Prohibitions:**
- Do not set capacity below 36 SUs — minimum for dedicated cluster

**ASA-004 Prohibitions:**
- Do not omit Execution logs — they track runtime errors and processing issues

### Anti-Patterns

- **Don't**: Do not use connection strings for input/output authentication
  **Instead**: Use managed identity (authenticationMode: Msi) for all data connections
- **Don't**: Do not set outputErrorPolicy to Drop without explicit error handling
  **Instead**: Use Stop policy and configure alerts on error metrics

### References

- [Stream Analytics documentation](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-introduction)
- [Stream Analytics managed identity](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-managed-identities-overview)

---

## Synapse Workspace

**File**: `synapse-workspace.policy.yaml`
**Services**: synapse-workspace

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| SYN-001 | required | Deploy Synapse Workspace with managed VNet, managed identity, and public access disabled |
| SYN-002 | required | Configure Entra-only authentication for Synapse SQL pools |
| SYN-003 | required | Create private endpoints for all Synapse endpoints (SQL, SqlOnDemand, Dev) |
| SYN-004 | recommended | Enable diagnostic settings for Synapse workspace audit logs |

**SYN-001 Prohibitions:**
- Do not enable publicNetworkAccess — use private endpoints
- Do not disable preventDataExfiltration — it allows data to leave the managed VNet
- Do not hardcode sqlAdministratorLoginPassword in templates — use Key Vault references
- Do not skip managed VNet configuration — pipelines and Spark will use public internet

**SYN-002 Prohibitions:**
- Do not use SQL authentication in production — use Entra-only auth

**SYN-003 Prohibitions:**
- Do not skip any of the three private endpoints — partial coverage leaves endpoints exposed

**SYN-004 Prohibitions:**
- Do not skip SynapseRbacOperations logs — they track permission changes

### Anti-Patterns

- **Don't**: Do not deploy Synapse without managed virtual network
  **Instead**: Enable managedVirtualNetwork to isolate Spark and pipeline traffic
- **Don't**: Do not use SQL authentication for Synapse SQL pools
  **Instead**: Enable Entra-only authentication via azureADOnlyAuthentications

### References

- [Synapse Analytics security](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-vnet)
- [Synapse private endpoints](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-private-endpoints)

---
