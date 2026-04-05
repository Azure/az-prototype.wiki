# Reserved Instances
Governance policies for Reserved Instances

**Domain:** `cost`

### Patterns

| Name | Description |
| ---- | ----------- |
| Reservation strategy for production workloads | After 1-2 months of production data, analyze Azure Advisor recommendations and purchase 1-year reservations for stable baseline compute. Use savings plans for flexible workloads |
| Tag-based reservation tracking | Tag reservation-eligible resources with ReservationEligible, ReservationTerm, and service-specific metadata for cost tracking |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not purchase reservations before production workloads are stable | Wait 1-2 months for usage data; use Azure Advisor reservation recommendations |
| Do not purchase 3-year reservations for new workloads | Start with 1-year reservations; upgrade to 3-year after confirming workload stability |
| Do not reserve compute for dev/POC environments | Use pay-as-you-go, serverless, burstable, and spot instances for dev/POC |
| Do not reserve more capacity than your measured baseline | Reserve the stable baseline; let autoscale/pay-as-you-go handle spikes |

### References

- [Azure Reserved VM Instances](https://learn.microsoft.com/azure/cost-management-billing/reservations/save-compute-costs-reservations)
- [Azure Savings Plans](https://learn.microsoft.com/azure/cost-management-billing/savings-plan/savings-plan-compute-overview)
- [Cosmos DB reserved capacity](https://learn.microsoft.com/azure/cosmos-db/reserved-capacity)
- [SQL Database reserved capacity](https://learn.microsoft.com/azure/azure-sql/database/reserved-capacity-overview)
- [Azure Advisor cost recommendations](https://learn.microsoft.com/azure/advisor/advisor-cost-recommendations)

<hr />

### Checks (28)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-001](#WAF-COST-RI-001)</span> | Recommended | Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-001](#WAF-COST-RI-001)</span> | Recommended | Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-001](#WAF-COST-RI-001)</span> | Recommended | Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-001](#WAF-COST-RI-001)</span> | Recommended | Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-001](#WAF-COST-RI-001)</span> | Recommended | Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-001](#WAF-COST-RI-001)</span> | Recommended | Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-001](#WAF-COST-RI-001)</span> | Recommended | Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-002](#WAF-COST-RI-002)</span> | Recommended | Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-002](#WAF-COST-RI-002)</span> | Recommended | Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-002](#WAF-COST-RI-002)</span> | Recommended | Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-002](#WAF-COST-RI-002)</span> | Recommended | Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-002](#WAF-COST-RI-002)</span> | Recommended | Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-002](#WAF-COST-RI-002)</span> | Recommended | Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-002](#WAF-COST-RI-002)</span> | Recommended | Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-003](#WAF-COST-RI-003)</span> | Recommended | Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-003](#WAF-COST-RI-003)</span> | Recommended | Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-003](#WAF-COST-RI-003)</span> | Recommended | Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-003](#WAF-COST-RI-003)</span> | Recommended | Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-003](#WAF-COST-RI-003)</span> | Recommended | Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-003](#WAF-COST-RI-003)</span> | Recommended | Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-003](#WAF-COST-RI-003)</span> | Recommended | Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-004](#WAF-COST-RI-004)</span> | Recommended | Recommend SQL Database reserved capacity for production vCore databases with stable utilization |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-004](#WAF-COST-RI-004)</span> | Recommended | Recommend SQL Database reserved capacity for production vCore databases with stable utilization |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-004](#WAF-COST-RI-004)</span> | Recommended | Recommend SQL Database reserved capacity for production vCore databases with stable utilization |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-004](#WAF-COST-RI-004)</span> | Recommended | Recommend SQL Database reserved capacity for production vCore databases with stable utilization |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-004](#WAF-COST-RI-004)</span> | Recommended | Recommend SQL Database reserved capacity for production vCore databases with stable utilization |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-004](#WAF-COST-RI-004)</span> | Recommended | Recommend SQL Database reserved capacity for production vCore databases with stable utilization |
| <span style="text-wrap:nowrap;">[WAF-COST-RI-004](#WAF-COST-RI-004)</span> | Recommended | Recommend SQL Database reserved capacity for production vCore databases with stable utilization |

<hr />

## WAF-COST-RI-001
Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months

**Severity:** Recommended  
**Rationale:** 1-year reservations save 30-40% over pay-as-you-go; 3-year reservations save 55-65%. Only applicable to stable production workloads  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-RI-001
Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months

**Severity:** Recommended  
**Rationale:** 1-year reservations save 30-40% over pay-as-you-go; 3-year reservations save 55-65%. Only applicable to stable production workloads  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-COST-RI-001
Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months

**Severity:** Recommended  
**Rationale:** 1-year reservations save 30-40% over pay-as-you-go; 3-year reservations save 55-65%. Only applicable to stable production workloads  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-COST-RI-001
Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months

**Severity:** Recommended  
**Rationale:** 1-year reservations save 30-40% over pay-as-you-go; 3-year reservations save 55-65%. Only applicable to stable production workloads  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-COST-RI-001
Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months

**Severity:** Recommended  
**Rationale:** 1-year reservations save 30-40% over pay-as-you-go; 3-year reservations save 55-65%. Only applicable to stable production workloads  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-RI-001
Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months

**Severity:** Recommended  
**Rationale:** 1-year reservations save 30-40% over pay-as-you-go; 3-year reservations save 55-65%. Only applicable to stable production workloads  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.Cache/redis

<hr />

## WAF-COST-RI-001
Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months

**Severity:** Recommended  
**Rationale:** 1-year reservations save 30-40% over pay-as-you-go; 3-year reservations save 55-65%. Only applicable to stable production workloads  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-COST-RI-002
Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type

**Severity:** Recommended  
**Rationale:** Savings Plans provide 15-25% savings with flexibility to change compute type, unlike reservations which are locked to a specific VM size and region  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-RI-002
Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type

**Severity:** Recommended  
**Rationale:** Savings Plans provide 15-25% savings with flexibility to change compute type, unlike reservations which are locked to a specific VM size and region  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-COST-RI-002
Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type

**Severity:** Recommended  
**Rationale:** Savings Plans provide 15-25% savings with flexibility to change compute type, unlike reservations which are locked to a specific VM size and region  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-COST-RI-002
Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type

**Severity:** Recommended  
**Rationale:** Savings Plans provide 15-25% savings with flexibility to change compute type, unlike reservations which are locked to a specific VM size and region  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-COST-RI-002
Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type

**Severity:** Recommended  
**Rationale:** Savings Plans provide 15-25% savings with flexibility to change compute type, unlike reservations which are locked to a specific VM size and region  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-RI-002
Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type

**Severity:** Recommended  
**Rationale:** Savings Plans provide 15-25% savings with flexibility to change compute type, unlike reservations which are locked to a specific VM size and region  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.Cache/redis

<hr />

## WAF-COST-RI-002
Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type

**Severity:** Recommended  
**Rationale:** Savings Plans provide 15-25% savings with flexibility to change compute type, unlike reservations which are locked to a specific VM size and region  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-COST-RI-003
Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption

**Severity:** Recommended  
**Rationale:** Cosmos DB 1-year reserved capacity saves ~20% on provisioned throughput; 3-year saves ~30%. Only for provisioned (not serverless) accounts  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-RI-003
Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption

**Severity:** Recommended  
**Rationale:** Cosmos DB 1-year reserved capacity saves ~20% on provisioned throughput; 3-year saves ~30%. Only for provisioned (not serverless) accounts  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-COST-RI-003
Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption

**Severity:** Recommended  
**Rationale:** Cosmos DB 1-year reserved capacity saves ~20% on provisioned throughput; 3-year saves ~30%. Only for provisioned (not serverless) accounts  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-COST-RI-003
Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption

**Severity:** Recommended  
**Rationale:** Cosmos DB 1-year reserved capacity saves ~20% on provisioned throughput; 3-year saves ~30%. Only for provisioned (not serverless) accounts  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-COST-RI-003
Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption

**Severity:** Recommended  
**Rationale:** Cosmos DB 1-year reserved capacity saves ~20% on provisioned throughput; 3-year saves ~30%. Only for provisioned (not serverless) accounts  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-RI-003
Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption

**Severity:** Recommended  
**Rationale:** Cosmos DB 1-year reserved capacity saves ~20% on provisioned throughput; 3-year saves ~30%. Only for provisioned (not serverless) accounts  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.Cache/redis

<hr />

## WAF-COST-RI-003
Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption

**Severity:** Recommended  
**Rationale:** Cosmos DB 1-year reserved capacity saves ~20% on provisioned throughput; 3-year saves ~30%. Only for provisioned (not serverless) accounts  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-COST-RI-004
Recommend SQL Database reserved capacity for production vCore databases with stable utilization

**Severity:** Recommended  
**Rationale:** SQL reserved capacity saves ~30-40% on provisioned vCore compute (not serverless). Only for databases with consistent CPU usage  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-RI-004
Recommend SQL Database reserved capacity for production vCore databases with stable utilization

**Severity:** Recommended  
**Rationale:** SQL reserved capacity saves ~30-40% on provisioned vCore compute (not serverless). Only for databases with consistent CPU usage  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-COST-RI-004
Recommend SQL Database reserved capacity for production vCore databases with stable utilization

**Severity:** Recommended  
**Rationale:** SQL reserved capacity saves ~30-40% on provisioned vCore compute (not serverless). Only for databases with consistent CPU usage  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-COST-RI-004
Recommend SQL Database reserved capacity for production vCore databases with stable utilization

**Severity:** Recommended  
**Rationale:** SQL reserved capacity saves ~30-40% on provisioned vCore compute (not serverless). Only for databases with consistent CPU usage  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-COST-RI-004
Recommend SQL Database reserved capacity for production vCore databases with stable utilization

**Severity:** Recommended  
**Rationale:** SQL reserved capacity saves ~30-40% on provisioned vCore compute (not serverless). Only for databases with consistent CPU usage  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-RI-004
Recommend SQL Database reserved capacity for production vCore databases with stable utilization

**Severity:** Recommended  
**Rationale:** SQL reserved capacity saves ~30-40% on provisioned vCore compute (not serverless). Only for databases with consistent CPU usage  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.Cache/redis

<hr />

## WAF-COST-RI-004
Recommend SQL Database reserved capacity for production vCore databases with stable utilization

**Severity:** Recommended  
**Rationale:** SQL reserved capacity saves ~30-40% on provisioned vCore compute (not serverless). Only for databases with consistent CPU usage  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />
