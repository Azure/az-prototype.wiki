# Reliability Policies

**4 services, 20 rules**

---

## Backup Recovery

**File**: `backup-recovery.policy.yaml`
**Services**: sql-database, cosmos-db, postgresql-flexible, mysql-flexible, storage, key-vault, recovery-services, backup-vault, aks, virtual-machines

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| WAF-REL-BKP-001 | **[required]** Configure automated backup for ALL data services.  Every database, storage account, and key vault MUST have automated backup enabled with retention policies matching the environment tier.  SQL Database and PostgreSQL Flexible have built-in automated backups — configure retention.  Cosmos DB has continuous backup mode.  Storage accounts use soft delete and versioning.  Key Vault uses soft delete and purge protection.  NEVER deploy a data service without backup configuration.<br /><br />NEVER: NEVER deploy a data service without backup configuration — data loss is unrecoverable<br />NEVER: NEVER set SQL backup retention below 7 days for dev or 14 days for production<br />NEVER: NEVER use Periodic backup mode for Cosmos DB — Continuous mode provides sub-second RPO<br />NEVER: NEVER set PostgreSQL backup retention below 7 days for dev or 30 days for production<br />NEVER: NEVER disable blob soft delete or versioning on production storage accounts<br />NEVER: NEVER disable Key Vault purge protection — it prevents permanent secret/key/certificate destruction<br />NEVER: NEVER use LocallyRedundant backup storage for production SQL databases — use Geo for DR | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-REL-BKP-002 | **[required]** Deploy a Recovery Services vault for VM backups with geo-redundant storage, soft delete, immutability, and backup policies.  Every production VM MUST be protected by a Recovery Services vault. Configure backup policies with daily backups, weekly/monthly/yearly retention, and cross-region restore capability.<br /><br />NEVER: NEVER deploy production VMs without Recovery Services vault backup protection<br />NEVER: NEVER use LocallyRedundant storage for production vault — GRS is required for regional disaster recovery<br />NEVER: NEVER disable soft delete on Recovery Services vault — backup data cannot be recovered after deletion<br />NEVER: NEVER set daily retention below 7 days for dev or 30 days for production<br />NEVER: NEVER configure backup storage redundancy after protecting items — it cannot be changed once items are registered | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-REL-BKP-003 | **[required]** Configure point-in-time restore (PITR) for all production databases. SQL Database supports PITR within the short-term retention window (7-35 days).  Cosmos DB Continuous backup enables PITR to any second within the retention period (7 or 30 days).  PostgreSQL Flexible supports PITR within the backup retention window (7-35 days).  PITR is the primary recovery mechanism for application bugs, accidental deletes, and data corruption — it is NOT optional.<br /><br />NEVER: NEVER set SQL Database PITR retention below 7 days — minimum recovery window must cover a full week<br />NEVER: NEVER use Periodic backup mode for production Cosmos DB — Continuous mode is required for PITR<br />NEVER: NEVER set PostgreSQL backup retention below 7 days — insufficient for detecting and recovering from data corruption<br />NEVER: NEVER assume PITR restores in-place — SQL and PostgreSQL PITR creates a NEW server/database; plan for DNS/connection string updates | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-REL-BKP-004 | **[required]** Configure geo-redundant backup storage for all production data services.  SQL Database must use Geo backup storage redundancy. PostgreSQL Flexible must enable geoRedundantBackup.  Storage accounts must use GZRS or RA-GZRS for critical data.  Recovery Services vaults must use GeoRedundant storage with cross-region restore enabled.  Backup data must survive a full regional outage.<br /><br />NEVER: NEVER use Local or Zone backup storage redundancy for production SQL databases — regional failure causes backup loss<br />NEVER: NEVER disable geo-redundant backup for production PostgreSQL Flexible servers<br />NEVER: NEVER use Standard_LRS or Standard_ZRS for production storage containing critical data — use Standard_GZRS or Standard_RAGZRS<br />NEVER: NEVER use LocallyRedundant storage for production Recovery Services vaults<br />NEVER: NEVER disable cross-region restore on geo-redundant Recovery Services vaults — it is needed for regional DR | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-REL-BKP-005 | **[recommended]** Implement backup verification and restore testing automation. Deploy Azure Automation runbooks or Logic Apps that periodically validate backup health, test restores to a staging environment, and alert on backup failures.  Backup without tested restores is a false sense of security.  Use Recovery Services vault backup reports and Azure Monitor alerts to track backup health.<br /><br />NEVER: NEVER deploy backup without alerting on failures — silent backup failures cause data loss<br />NEVER: NEVER assume backups are valid without periodic restore testing<br />NEVER: NEVER ignore backup health reports — review weekly at minimum | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Deploying databases without any backup configuration
  **Instead**: Configure automated backups with retention matching environment tier (7+ days dev, 30+ days prod)
- **Don't**: Using locally-redundant backup storage for production workloads
  **Instead**: Use geo-redundant backup storage (GRS) for Recovery Services vaults and SQL databases
- **Don't**: Deploying VMs without Recovery Services vault protection
  **Instead**: Protect every production VM with a Recovery Services vault backup policy
- **Don't**: Setting backup retention to the minimum without business justification
  **Instead**: Set retention based on recovery requirements — 14+ days short-term, 12+ months long-term for production
- **Don't**: Using Cosmos DB Periodic backup mode for production
  **Instead**: Use Continuous backup mode for near-zero RPO and point-in-time restore capability
- **Don't**: Disabling Key Vault purge protection
  **Instead**: Always enable purge protection — it prevents permanent destruction of secrets, keys, and certificates

<details><summary>References</summary>

- [Azure Well-Architected Framework — Design for recovery](https://learn.microsoft.com/azure/well-architected/reliability/recovery-design)
- [SQL Database automated backups](https://learn.microsoft.com/azure/azure-sql/database/automated-backups-overview)
- [Cosmos DB continuous backup](https://learn.microsoft.com/azure/cosmos-db/continuous-backup-restore-introduction)
- [Recovery Services vault overview](https://learn.microsoft.com/azure/backup/backup-azure-recovery-services-vault-overview)
- [PostgreSQL Flexible backup and restore](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-backup-restore)

</details>

---

## Deployment Safety

**File**: `deployment-safety.policy.yaml`
**Services**: app-service, container-apps, aks, functions, container-registry, virtual-machines, vmss

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| WAF-REL-DEPLOY-001 | **[required]** Implement blue-green or canary deployment for ALL production services.  App Service MUST use deployment slots (staging slot with auto-swap or manual swap).  Container Apps MUST use revision- based traffic splitting (route percentage of traffic to new revision).  AKS MUST use rolling update strategy with max surge and max unavailable.  Functions MUST use deployment slots for premium/dedicated plans.  NEVER deploy directly to production without a staging phase.<br /><br />NEVER: NEVER deploy directly to production without a staging slot or canary revision — bad deploys affect 100% of users<br />NEVER: NEVER use App Service Basic tier in production — deployment slots require Standard tier or higher<br />NEVER: NEVER set Container Apps activeRevisionsMode to Single for production — Multiple mode is required for traffic splitting<br />NEVER: NEVER set AKS rolling update maxUnavailable > 0 without explicit justification — zero-downtime requires maxUnavailable: 0<br />NEVER: NEVER deploy without readiness probes — new replicas receive traffic before they are ready, causing errors<br />NEVER: NEVER use 'latest' image tag in production — use explicit version tags for reproducibility and rollback | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-REL-DEPLOY-002 | **[required]** Validate application health BEFORE shifting production traffic to a new deployment.  App Service slots MUST pass health check validation before swap.  Container Apps canary revisions MUST pass readiness probes before receiving traffic.  AKS deployments MUST have readiness probes that validate application health including downstream dependencies.  Health validation MUST check database connectivity, cache availability, and external API reachability — not just HTTP 200 from the root endpoint.<br /><br />NEVER: NEVER swap deployment slots without health check validation — unhealthy code reaches production<br />NEVER: NEVER omit readiness probes on Container App or AKS containers — traffic reaches unready replicas<br />NEVER: NEVER use the root path (/) as the health check endpoint — it does not validate downstream dependencies<br />NEVER: NEVER set failureThreshold to 1 for readiness probes — transient failures cause unnecessary traffic removal<br />NEVER: NEVER skip startup probes for applications with slow initialization — readiness probes will fail and restart the container | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-REL-DEPLOY-003 | **[required]** Ensure every production deployment has a tested rollback path. App Service MUST be able to swap back to the previous slot. Container Apps MUST be able to shift 100% traffic back to the previous revision.  AKS MUST have previous deployment revision history preserved.  Container Registry MUST retain previous image versions.  Terraform state MUST be stored remotely with versioning to enable state rollback.  Rollback MUST be executable within 5 minutes.<br /><br />NEVER: NEVER deploy without a tested rollback path — forward-fix under pressure is error-prone and slow<br />NEVER: NEVER delete previous Container App revisions immediately after deployment — retain for rollback<br />NEVER: NEVER set ACR retention policy below 14 days — previous image versions are needed for rollback<br />NEVER: NEVER store Terraform state locally — use remote backend with versioning for state protection and rollback<br />NEVER: NEVER use Standard_LRS for Terraform state storage — state loss requires full infrastructure reimport<br />NEVER: NEVER overwrite image tags (e.g., latest) in production — use unique version tags for each deployment | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-REL-DEPLOY-004 | **[required]** ALL infrastructure MUST be defined as code (Terraform or Bicep). NEVER make manual changes to production infrastructure — all changes must go through the IaC pipeline.  Terraform state MUST be stored in a remote backend (Azure Storage) with locking (Azure Blob lease).  Enable drift detection to identify manual changes.  Use separate state files per environment (dev, staging, production) to isolate blast radius.<br /><br />NEVER: NEVER make manual changes to production infrastructure — all changes must go through IaC pipeline<br />NEVER: NEVER store Terraform state locally for shared infrastructure — use remote backend with locking<br />NEVER: NEVER use storage account keys for state backend authentication — use Entra ID (use_azuread_auth = true)<br />NEVER: NEVER share state files across environments — use separate state files per environment<br />NEVER: NEVER skip drift detection — run terraform plan or az deployment what-if on a regular schedule<br />NEVER: NEVER use ARM Complete deployment mode without explicit approval — it deletes unmanaged resources | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-REL-DEPLOY-005 | **[required]** Use immutable infrastructure patterns for ALL containerized workloads.  Container images MUST be versioned with unique tags (git SHA, build number, or semantic version) — NEVER use mutable tags like 'latest'.  Images MUST be built once and promoted through environments (dev -> staging -> production) without rebuilding.  NEVER modify running containers in place — deploy new immutable images.  ACR MUST have content trust and image quarantine for production images.<br /><br />NEVER: NEVER use the 'latest' image tag in production — it is mutable and prevents reliable rollback<br />NEVER: NEVER enable ACR admin user — use managed identity with AcrPull/AcrPush RBAC roles<br />NEVER: NEVER modify running containers in place (SSH, exec, file copy) — deploy new immutable images<br />NEVER: NEVER rebuild images for different environments — build once, promote the same image artifact<br />NEVER: NEVER deploy unsigned images to production — enable content trust (Notary) on ACR<br />NEVER: NEVER skip image scanning — enable quarantine policy to hold images until vulnerability scan completes | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |

### Anti-Patterns

- **Don't**: Deploying directly to production without a staging phase
  **Instead**: Use deployment slots (App Service), revision traffic splitting (Container Apps), or rolling updates (AKS)
- **Don't**: Using mutable image tags like 'latest' in production
  **Instead**: Tag images with immutable identifiers (git SHA, build number, semantic version)
- **Don't**: Making manual changes to production infrastructure
  **Instead**: Define all infrastructure as code and apply changes through CI/CD pipelines
- **Don't**: Storing Terraform state locally
  **Instead**: Use Azure Storage remote backend with versioning, locking, and Entra ID authentication
- **Don't**: Deploying without rollback capability
  **Instead**: Ensure every deployment has a tested rollback path executable within 5 minutes
- **Don't**: Rebuilding container images for each environment
  **Instead**: Build once, promote the same image artifact through dev, staging, production

<details><summary>References</summary>

- [Azure Well-Architected Framework — Keep it simple](https://learn.microsoft.com/azure/well-architected/reliability/simplify)
- [App Service deployment slots](https://learn.microsoft.com/azure/app-service/deploy-staging-slots)
- [Container Apps traffic splitting](https://learn.microsoft.com/azure/container-apps/traffic-splitting)
- [Terraform remote state in Azure](https://learn.microsoft.com/azure/developer/terraform/store-state-in-azure-storage)
- [Immutable infrastructure pattern](https://learn.microsoft.com/azure/architecture/guide/design-principles/immutable-infrastructure)
- [Blue-green deployment pattern](https://learn.microsoft.com/azure/architecture/example-scenario/blue-green-spring/blue-green-spring)

</details>

---

## Fault Tolerance

**File**: `fault-tolerance.policy.yaml`
**Services**: container-apps, app-service, functions, aks, api-management, service-bus, event-hubs, redis-cache, cosmos-db, sql-database, load-balancer, application-gateway

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| WAF-REL-FT-001 | **[required]** Implement the circuit breaker pattern for ALL external service calls. Circuit breakers prevent cascading failures by stopping calls to a failing dependency after a threshold of consecutive errors.  Use Dapr resiliency policies for Container Apps, Polly for .NET applications, resilience4j for Java, and APIM circuit breaker policy for API gateway-level protection.  Every circuit breaker MUST define: failure threshold, open duration (timeout), and half-open probe count.<br /><br />NEVER: NEVER call external services without a circuit breaker — cascading failures will take down the entire system<br />NEVER: NEVER set circuit breaker trip threshold to 1 — single transient failures will open the circuit prematurely<br />NEVER: NEVER set circuit breaker timeout (open duration) longer than 5 minutes — stuck-open circuits cause prolonged outages<br />NEVER: NEVER use circuit breakers without also configuring retry with backoff — they complement each other | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-REL-FT-002 | **[required]** Configure retry policies with exponential backoff and jitter for ALL external service calls.  Azure SDK clients have built-in retry policies — configure them explicitly rather than relying on defaults. For custom HTTP calls, implement exponential backoff with jitter to avoid thundering herd effects.  Maximum retry count MUST be bounded (3-5 retries).  Base delay MUST start at 1-2 seconds. Jitter MUST be added to prevent synchronized retries.<br /><br />NEVER: NEVER make external calls without retry logic — transient failures are guaranteed in distributed systems<br />NEVER: NEVER use fixed-interval retry — use exponential backoff to avoid overwhelming recovering services<br />NEVER: NEVER retry without jitter — synchronized retries from multiple clients create thundering herd effects<br />NEVER: NEVER retry indefinitely — cap retries at 3-5 attempts to prevent resource exhaustion<br />NEVER: NEVER retry non-idempotent operations (POST creating resources) without idempotency keys<br />NEVER: NEVER retry on 4xx client errors (except 429 Too Many Requests) — they will never succeed | `cloud-architect`, `app-developer` |
| WAF-REL-FT-003 | **[required]** Implement bulkhead isolation to prevent a single failing component from consuming all system resources.  Container Apps and AKS MUST have resource limits (CPU/memory) per container.  AKS MUST have Pod Disruption Budgets (PDBs) to ensure minimum availability during voluntary disruptions.  Thread pools and connection pools MUST be bounded.  Separate critical and non-critical workloads into different compute instances.<br /><br />NEVER: NEVER deploy containers without CPU and memory limits — unlimited containers can starve the entire node<br />NEVER: NEVER set Container Apps maxReplicas to 0 or unbounded — cap scaling to prevent runaway cost and resource exhaustion<br />NEVER: NEVER deploy AKS workloads without Pod Disruption Budgets — voluntary disruptions (upgrades, scaling) may take down all replicas<br />NEVER: NEVER deploy AKS namespaces without ResourceQuotas — a single tenant can exhaust cluster resources<br />NEVER: NEVER use unbounded connection pools — set maximum connections per dependency<br />NEVER: NEVER set minReplicas to 0 for production services — cold start latency causes request failures | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-REL-FT-004 | **[recommended]** Implement graceful degradation patterns so that partial failures do not cause total service unavailability.  Use feature flags to disable non-critical features when dependencies fail.  Configure fallback endpoints and cached responses.  Implement degraded mode that serves stale data or reduced functionality rather than returning errors.  Azure App Configuration with feature filters provides centralized feature flag management.<br /><br />NEVER: NEVER return 500 errors when a non-critical dependency fails — serve degraded content or cached responses<br />NEVER: NEVER hardcode feature flags in application code — use Azure App Configuration for centralized management<br />NEVER: NEVER deploy App Configuration without disableLocalAuth and managed identity — use RBAC for authentication<br />NEVER: NEVER couple critical path operations to non-critical dependencies — use async processing for non-essential features | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-REL-FT-005 | **[required]** Use queue-based load leveling for all workloads with variable or bursty traffic patterns.  Place Service Bus queues or Event Hubs between producers and consumers to absorb traffic spikes and decouple processing rate from arrival rate.  Service Bus Premium tier provides zone redundancy, large message support, and FIFO ordering.  Event Hubs is for high-throughput streaming (millions of events/sec).  NEVER process high-volume workloads synchronously without a buffer.<br /><br />NEVER: NEVER process high-volume or bursty workloads synchronously without a queue buffer — overload causes cascading failures<br />NEVER: NEVER use Service Bus connection strings — use managed identity with disableLocalAuth = true<br />NEVER: NEVER deploy Service Bus Standard tier for production — Premium tier is required for zone redundancy and large messages<br />NEVER: NEVER set maxDeliveryCount above 20 — poison messages must reach dead-letter queue quickly<br />NEVER: NEVER ignore dead-letter queues — monitor and alert on dead-letter queue depth<br />NEVER: NEVER set lockDuration below 1 minute — short locks cause duplicate processing when consumers are slow | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |

### Anti-Patterns

- **Don't**: Making synchronous calls to external services without timeout or circuit breaker
  **Instead**: Wrap all external calls with circuit breaker + retry + timeout using Polly, resilience4j, or Dapr
- **Don't**: Deploying containers without CPU and memory resource limits
  **Instead**: Set explicit CPU and memory limits on every container to prevent resource starvation
- **Don't**: Processing bursty workloads synchronously without a message queue
  **Instead**: Use Service Bus or Event Hub as a buffer between producers and consumers
- **Don't**: Hardcoding feature flags in application code
  **Instead**: Use Azure App Configuration for centralized feature flag management with instant toggle capability
- **Don't**: Using Service Bus connection strings instead of managed identity
  **Instead**: Disable local auth (disableLocalAuth: true) and use RBAC with managed identity
- **Don't**: Deploying AKS workloads without Pod Disruption Budgets
  **Instead**: Create PDBs with minAvailable or maxUnavailable to protect availability during voluntary disruptions

<details><summary>References</summary>

- [Azure Well-Architected Framework — Design for resilience](https://learn.microsoft.com/azure/well-architected/reliability/design-resiliency)
- [Circuit breaker pattern](https://learn.microsoft.com/azure/architecture/patterns/circuit-breaker)
- [Retry pattern with exponential backoff](https://learn.microsoft.com/azure/architecture/patterns/retry)
- [Bulkhead pattern](https://learn.microsoft.com/azure/architecture/patterns/bulkhead)
- [Queue-based load leveling pattern](https://learn.microsoft.com/azure/architecture/patterns/queue-based-load-leveling)
- [Graceful degradation pattern](https://learn.microsoft.com/azure/architecture/patterns/graceful-degradation)

</details>

---

## High Availability

**File**: `high-availability.policy.yaml`
**Services**: sql-database, cosmos-db, storage, aks, container-apps, redis-cache, service-bus, app-service, functions, virtual-machines, vmss, load-balancer, application-gateway, front-door, traffic-manager, postgresql-flexible

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| WAF-REL-HA-001 | **[recommended]** Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.<br /><br />NEVER: NEVER deploy production PaaS services without zone redundancy — a single datacenter failure will cause a full outage<br />NEVER: NEVER use Standard_LRS for production storage accounts — use Standard_ZRS or Standard_GZRS<br />NEVER: NEVER deploy AKS node pools without availabilityZones — nodes concentrated in one datacenter are a SPOF<br />NEVER: NEVER use Basic/Standard tier Redis in production — only Premium tier supports zone redundancy<br />NEVER: NEVER deploy Service Bus Standard tier for production — Premium tier is required for zone redundancy<br />NEVER: NEVER set PostgreSQL Flexible highAvailability.mode to SameZone for production — use ZoneRedundant<br />NEVER: NEVER omit zoneRedundant on Container Apps Environment for production workloads<br />NEVER: NEVER deploy SQL Database without zoneRedundant = true for General Purpose or Business Critical tiers | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-REL-HA-002 | **[recommended]** Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.<br /><br />NEVER: NEVER use single-region deployment for workloads requiring SLA > 99.9% — multi-region is required<br />NEVER: NEVER use Traffic Manager for HTTP workloads — use Front Door for sub-second failover and WAF integration<br />NEVER: NEVER set both origin priorities to different values for active-active — use same priority with equal weights<br />NEVER: NEVER omit health probe settings on Front Door origin groups — unhealthy origins must be detected automatically<br />NEVER: NEVER use Front Door Standard tier for production — Premium tier is required for Private Link origins and WAF | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-REL-HA-003 | **[required]** Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.<br /><br />NEVER: NEVER deploy production VMs without specifying zones — VMs without zones may land in any datacenter<br />NEVER: NEVER use Standard_LRS managed disks with zonal VMs — use Premium_ZRS or StandardSSD_ZRS for zone resilience<br />NEVER: NEVER use availability sets for new deployments — availability zones provide superior fault isolation<br />NEVER: NEVER set platformFaultDomainCount > 1 for zone-spanning VMSS — use 1 for max spreading<br />NEVER: NEVER disable automatic repairs on production VMSS — unhealthy instances must be replaced automatically | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-REL-HA-004 | **[required]** Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.<br /><br />NEVER: NEVER use TCP-only health probes in production — they miss application-level failures (database down, OOM, deadlock)<br />NEVER: NEVER set health probe intervals longer than 30 seconds — slow detection means prolonged traffic to unhealthy backends<br />NEVER: NEVER omit health probes on load-balanced services — traffic will continue flowing to failed backends indefinitely<br />NEVER: NEVER use the root path (/) for health probes — use a dedicated /healthz endpoint that checks downstream dependencies<br />NEVER: NEVER set unhealthyThreshold to 1 — a single failed probe causes premature removal; use 2-3 for stability | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-REL-HA-005 | **[recommended]** Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.<br /><br />NEVER: NEVER deploy production SQL databases without failover groups or active geo-replication — RPO is limited to last backup (hours)<br />NEVER: NEVER set failoverWithDataLossGracePeriodMinutes below 30 — too aggressive causes unnecessary failovers<br />NEVER: NEVER disable automatic failover on Cosmos DB with multiple regions — manual failover requires human intervention during outages<br />NEVER: NEVER use Strong consistency for multi-region Cosmos DB writes — it requires synchronous cross-region replication and dramatically increases latency | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Deploying all resources in a single availability zone without zone redundancy
  **Instead**: Spread resources across availability zones 1, 2, and 3 for datacenter-level fault tolerance
- **Don't**: Using TCP health probes that only check port availability
  **Instead**: Use HTTP/HTTPS health probes with /healthz endpoint that validates application and dependency health
- **Don't**: Relying on single-region deployment for production workloads
  **Instead**: Deploy to at least two regions with Front Door or Traffic Manager for automatic failover
- **Don't**: Using Standard_LRS storage for production data
  **Instead**: Use Standard_ZRS (zone-redundant) or Standard_GZRS (geo-zone-redundant) for production storage
- **Don't**: Deploying databases without geo-replication
  **Instead**: Configure SQL failover groups, Cosmos DB multi-region, or PostgreSQL read replicas for DR

<details><summary>References</summary>

- [Azure Well-Architected Framework — Reliability pillar](https://learn.microsoft.com/azure/well-architected/reliability/)
- [Availability zones and regions](https://learn.microsoft.com/azure/reliability/availability-zones-overview)
- [Azure Front Door — origins and origin groups](https://learn.microsoft.com/azure/frontdoor/origin)
- [SQL Database auto-failover groups](https://learn.microsoft.com/azure/azure-sql/database/auto-failover-group-overview)
- [Health endpoint monitoring pattern](https://learn.microsoft.com/azure/architecture/patterns/health-endpoint-monitoring)

</details>

---
