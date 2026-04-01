# Cost Optimization Policies

**4 services, 20 rules**

---

## Reserved Instances

**File**: `reserved-instances.policy.yaml`
**Services**: virtual-machines, sql-database, cosmos-db, app-service, aks, redis-cache, postgresql-flexible

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| RI-001 | recommended | Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months |
| RI-002 | recommended | Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type |
| RI-003 | recommended | Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption |
| RI-004 | recommended | Recommend SQL Database reserved capacity for production vCore databases with stable utilization |

**RI-001 Prohibitions:**
- NEVER recommend reserved instances for dev/POC environments — they require 1-3 year commitment
- NEVER recommend reservations before 1-2 months of production usage data
- NEVER recommend 3-year reserved instances without explicit cost-analyst approval and stakeholder sign-off
- NEVER purchase reservations for burstable B-series VMs — they are designed for variable workloads
- NEVER scope reservations to a single resource group unless the workload will remain in that group

**RI-002 Prohibitions:**
- NEVER recommend savings plans for dev/POC environments
- NEVER recommend both savings plans AND reservations for the same compute without calculating overlap
- NEVER recommend savings plans before understanding the workload's compute mix

**RI-003 Prohibitions:**
- NEVER recommend Cosmos DB reserved capacity for serverless accounts — serverless has no provisioned throughput to reserve
- NEVER recommend Cosmos DB reserved capacity for dev/POC — use serverless for zero idle cost
- NEVER reserve more RU/s than the measured baseline — spikes should use autoscale at pay-as-you-go rates
- NEVER recommend 3-year Cosmos DB reservations without confirmed production commitment

**RI-004 Prohibitions:**
- NEVER recommend SQL reserved capacity for serverless (GP_S_Gen5) databases — they auto-pause and have variable compute
- NEVER recommend SQL reserved capacity for DTU-based databases — convert to vCore first
- NEVER recommend SQL reserved capacity for dev/POC databases
- NEVER recommend 3-year SQL reservations without confirmed database sizing and growth projections
- NEVER recommend reservations for databases with average CPU utilization below 20% — consider downsizing or serverless first

### Anti-Patterns

- **Don't**: Do not purchase reservations before production workloads are stable
  **Instead**: Wait 1-2 months for usage data; use Azure Advisor reservation recommendations
- **Don't**: Do not purchase 3-year reservations for new workloads
  **Instead**: Start with 1-year reservations; upgrade to 3-year after confirming workload stability
- **Don't**: Do not reserve compute for dev/POC environments
  **Instead**: Use pay-as-you-go, serverless, burstable, and spot instances for dev/POC
- **Don't**: Do not reserve more capacity than your measured baseline
  **Instead**: Reserve the stable baseline; let autoscale/pay-as-you-go handle spikes

### References

- [Azure Reserved VM Instances](https://learn.microsoft.com/azure/cost-management-billing/reservations/save-compute-costs-reservations)
- [Azure Savings Plans](https://learn.microsoft.com/azure/cost-management-billing/savings-plan/savings-plan-compute-overview)
- [Cosmos DB reserved capacity](https://learn.microsoft.com/azure/cosmos-db/reserved-capacity)
- [SQL Database reserved capacity](https://learn.microsoft.com/azure/azure-sql/database/reserved-capacity-overview)
- [Azure Advisor cost recommendations](https://learn.microsoft.com/azure/advisor/advisor-cost-recommendations)

---

## Resource Lifecycle

**File**: `resource-lifecycle.policy.yaml`
**Services**: virtual-machines, storage, log-analytics, key-vault, recovery-services, resource-groups

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| LIFE-001 | required | Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start |
| LIFE-002 | required | Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days |
| LIFE-003 | required | Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance |
| LIFE-004 | required | Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production |
| LIFE-005 | required | Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project |
| LIFE-006 | required | Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds |

**LIFE-001 Prohibitions:**
- NEVER deploy dev/POC VMs without an auto-shutdown schedule
- NEVER set auto-shutdown status to Disabled — if a VM needs 24/7 uptime, it should be in a production resource group
- NEVER set auto-shutdown notification to Disabled — users must have the option to extend

**LIFE-002 Prohibitions:**
- NEVER deploy storage accounts without lifecycle management policies
- NEVER set lifecycle delete retention > 365 days for dev/POC
- NEVER use Archive tier for data that needs frequent access — rehydration takes up to 15 hours
- NEVER skip temp/staging cleanup rules — temporary data accumulates indefinitely without lifecycle policies

**LIFE-003 Prohibitions:**
- NEVER set Log Analytics retention > 90 days for dev/POC — excessive retention wastes budget
- NEVER remove daily ingestion cap for dev/POC workspaces — runaway logging can generate huge costs
- NEVER set retention below 30 days — it is the minimum and provides free retention
- NEVER use Free or Standalone SKU — PerGB2018 is the current pricing tier

**LIFE-004 Prohibitions:**
- NEVER disable soft-delete on Key Vault — it is now mandatory and cannot be disabled after creation
- NEVER set softDeleteRetentionInDays > 30 for dev/POC Key Vaults
- NEVER enable purge protection on dev/POC Key Vaults — it prevents resource group cleanup
- NEVER set blob soft-delete retention > 14 days for dev/POC
- NEVER deploy Recovery Services Vault for dev/POC unless backup is an explicit requirement

**LIFE-005 Prohibitions:**
- NEVER deploy resources without at minimum Environment, CostCenter, Owner, and Project tags
- NEVER use free-form tag values for Environment — restrict to 'dev', 'staging', 'prod'
- NEVER omit the ManagedBy tag — it distinguishes IaC-managed from manually-created resources
- NEVER hardcode tag values — always use variables/parameters for reusability

**LIFE-006 Prohibitions:**
- NEVER deploy a project without a budget resource and alert thresholds
- NEVER skip the 80% and 100% actual-spend thresholds — they are the primary early warnings
- NEVER skip the forecasted threshold — it provides advance warning before actual spend occurs
- NEVER set budget amount without consulting cost-analyst for estimation
- NEVER use only contactEmails without an action group — action groups support webhooks, Logic Apps, and runbook automation

### Anti-Patterns

- **Don't**: Do not deploy resources without cost tracking tags
  **Instead**: Apply Environment, CostCenter, Owner, and Project tags to every resource
- **Don't**: Do not set unlimited log retention for dev/POC
  **Instead**: Use 30 days for dev/POC; use 90 days with archive tier for production
- **Don't**: Do not forget to configure budget alerts
  **Instead**: Create a monthly budget with 50%, 80%, 100% actual and 120% forecasted thresholds
- **Don't**: Do not leave dev VMs running 24/7
  **Instead**: Configure auto-shutdown at 7 PM with 30-minute notification

### References

- [Azure Cost Management best practices](https://learn.microsoft.com/azure/cost-management-billing/costs/cost-mgt-best-practices)
- [Storage lifecycle management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
- [Log Analytics pricing](https://learn.microsoft.com/azure/azure-monitor/logs/cost-logs)
- [Azure budgets](https://learn.microsoft.com/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Azure tagging strategy](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)

---

## Scaling

**File**: `scaling.policy.yaml`
**Services**: app-service, container-apps, virtual-machines, vmss, cosmos-db, sql-database, aks, functions

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| SCALE-001 | required | Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods |
| SCALE-002 | required | Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers |
| SCALE-003 | required | Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads |
| SCALE-004 | required | Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads |
| SCALE-005 | required | Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production |

**SCALE-001 Prohibitions:**
- NEVER set autoscale maximum > 5 instances for dev/POC — cap costs with reasonable limits
- NEVER use scale-out threshold below 60% — premature scaling wastes compute
- NEVER use scale-in threshold above 40% — aggressive scale-in causes instability
- NEVER set cooldown below PT5M — short cooldowns cause flapping
- NEVER omit scale-in rules — scale-out without scale-in causes permanent cost increase

**SCALE-002 Prohibitions:**
- NEVER set minReplicas > 1 for dev/POC Container Apps — use 0 to enable scale-to-zero
- NEVER set maxReplicas > 5 for dev/POC — cap costs
- NEVER omit scaling rules — Container Apps defaults to 0-10 replicas with no trigger
- NEVER use minReplicas = 0 for production — cold starts impact availability

**SCALE-003 Prohibitions:**
- NEVER deploy VMSS without autoscale settings in any environment
- NEVER set VMSS minimum instances > 3 for dev/POC
- NEVER omit off-hours scaling profile for dev/POC workloads — schedule scale-down to save costs
- NEVER set scale-out threshold below 60% for VMSS — VM boot time is 2-5 minutes

**SCALE-004 Prohibitions:**
- NEVER use manual (fixed) throughput on Cosmos DB in production — always use autoscale
- NEVER set Cosmos DB autoscale maxThroughput above 10000 RU/s for dev/POC
- NEVER use individual databases when 3+ databases share a SQL server — use elastic pools
- NEVER set elastic pool perDatabaseSettings.minCapacity > 0 for dev databases — allow idle databases to release vCores

**SCALE-005 Prohibitions:**
- NEVER deploy AKS without cluster autoscaler enabled — fixed node counts waste resources
- NEVER set AKS system pool minCount > 3 for dev/POC
- NEVER use D-series or larger VMs for AKS system pools in dev/POC — use B-series burstable
- NEVER use spot VMs for production system pools — spot VMs can be evicted at any time
- NEVER set maxCount > 10 for dev/POC node pools

### Anti-Patterns

- **Don't**: Do not deploy compute resources with fixed instance counts
  **Instead**: Configure autoscale with appropriate min/max and metrics-based scaling rules
- **Don't**: Do not use the same scale configuration for dev and production
  **Instead**: Use lower minimums, lower maximums, and scale-to-zero where possible in dev
- **Don't**: Do not scale on a single metric
  **Instead**: Use CPU as the primary trigger; add memory, queue depth, or HTTP connections as secondary triggers

### References

- [Azure Autoscale overview](https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-overview)
- [Container Apps scaling](https://learn.microsoft.com/azure/container-apps/scale-app)
- [AKS cluster autoscaler](https://learn.microsoft.com/azure/aks/cluster-autoscaler)
- [Cosmos DB autoscale throughput](https://learn.microsoft.com/azure/cosmos-db/provision-throughput-autoscale)
- [SQL elastic pools](https://learn.microsoft.com/azure/azure-sql/database/elastic-pool-overview)

---

## Sku Selection

**File**: `sku-selection.policy.yaml`
**Services**: app-service, functions, container-apps, virtual-machines, sql-database, cosmos-db, postgresql-flexible, storage, load-balancer, front-door, vpn-gateway, redis-cache

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| COST-001 | required | Select appropriate compute SKU based on environment tier — B-series for dev/POC, D-series for production |
| COST-002 | required | Select appropriate database SKU based on environment tier — serverless/burstable for dev, provisioned/GP for production |
| COST-003 | required | Select appropriate storage redundancy — LRS for dev/POC, GRS or ZRS for production; use tiered access (Hot/Cool/Archive) |
| COST-004 | required | Select appropriate networking SKU — Basic for dev/POC, Standard for production |
| COST-005 | required | Select appropriate cache SKU — Basic C0 for dev/POC, Standard C1+ for staging, Premium for production clustering |

**COST-001 Prohibitions:**
- NEVER use Premium/PremiumV3 App Service Plans for dev/POC without written justification
- NEVER use Elastic Premium Functions plan for dev/POC — use Consumption (Y1)
- NEVER use D-series or F-series VMs for dev/POC — use B-series burstable
- NEVER use Dedicated workload profiles in Container Apps for dev/POC — use Consumption
- NEVER deploy Classic Cloud Services (PaaS) — use App Service or Container Apps
- NEVER use A-series or legacy VM SKUs — they are deprecated and cost-inefficient

**COST-002 Prohibitions:**
- NEVER use DTU-based SQL tiers (Basic, S0, S1) — always use vCore serverless or provisioned for cost predictability
- NEVER use provisioned throughput Cosmos DB for dev/POC — use Serverless capability
- NEVER use General Purpose or Memory Optimized PostgreSQL tiers for dev/POC — use Burstable
- NEVER set Cosmos DB fixed throughput (manual RU/s) in production — use autoscale
- NEVER use geo-redundant backup for dev/POC databases

**COST-003 Prohibitions:**
- NEVER use GRS/RAGRS/GZRS for dev/POC storage accounts — use LRS
- NEVER use Premium storage for blob/file workloads that do not require low-latency IOPS
- NEVER use Classic storage accounts — always use StorageV2
- NEVER use BlobStorage kind — use StorageV2 which supports all storage services
- NEVER leave large infrequently-accessed blobs in Hot tier — use lifecycle management to tier to Cool/Archive

**COST-004 Prohibitions:**
- NEVER use Premium Front Door for dev/POC — Standard is sufficient
- NEVER use VpnGw3/VpnGw4/VpnGw5 for dev/POC — VpnGw1 provides adequate throughput
- NEVER use Basic Load Balancer for production — it lacks availability zone support and SLA
- NEVER use legacy VPN Gateway SKUs (Basic) — they do not support IKEv2 or active-active
- NEVER deploy Application Gateway WAF v1 — use v2 for autoscaling and zone-redundancy

**COST-005 Prohibitions:**
- NEVER use Premium or Enterprise Redis for dev/POC without justification — Basic C0 is sufficient
- NEVER use Standard or Basic Redis for production workloads requiring clustering or persistence
- NEVER set shardCount > 4 for POC — each shard doubles cost
- NEVER enable Redis Enterprise for POC — use Premium P1 as the ceiling

### Anti-Patterns

- **Don't**: Do not use the same SKU for dev and production environments
  **Instead**: Use tiered SKU selection — burstable/basic/consumption for dev, standard/premium for production
- **Don't**: Do not select SKUs based solely on feature availability
  **Instead**: Balance features against cost — many premium features are unnecessary for POC validation
- **Don't**: Do not use Classic or deprecated resource types
  **Instead**: Use current-generation resource types (StorageV2, Gen5 SQL, Flexible PostgreSQL)

### References

- [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/)
- [App Service pricing](https://azure.microsoft.com/pricing/details/app-service/)
- [Azure SQL Database pricing](https://azure.microsoft.com/pricing/details/azure-sql-database/)
- [Cosmos DB pricing](https://azure.microsoft.com/pricing/details/cosmos-db/)
- [Azure Cache for Redis pricing](https://azure.microsoft.com/pricing/details/cache/)

---
