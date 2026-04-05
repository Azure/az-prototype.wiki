# Reserved Instances
Governance policies for Reserved Instances

**Domain:** `cost`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Reservation strategy for production workloads</td><td>After 1-2 months of production data, analyze Azure Advisor recommendations and purchase 1-year reservations for stable baseline compute. Use savings plans for flexible workloads</td></tr>
<tr><td>Tag-based reservation tracking</td><td>Tag reservation-eligible resources with ReservationEligible, ReservationTerm, and service-specific metadata for cost tracking</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not purchase reservations before production workloads are stable</td><td>Wait 1-2 months for usage data; use Azure Advisor reservation recommendations</td></tr>
<tr><td>Do not purchase 3-year reservations for new workloads</td><td>Start with 1-year reservations; upgrade to 3-year after confirming workload stability</td></tr>
<tr><td>Do not reserve compute for dev/POC environments</td><td>Use pay-as-you-go, serverless, burstable, and spot instances for dev/POC</td></tr>
<tr><td>Do not reserve more capacity than your measured baseline</td><td>Reserve the stable baseline; let autoscale/pay-as-you-go handle spikes</td></tr>
</tbody>
</table>

### References

- [Azure Reserved VM Instances](https://learn.microsoft.com/azure/cost-management-billing/reservations/save-compute-costs-reservations)
- [Azure Savings Plans](https://learn.microsoft.com/azure/cost-management-billing/savings-plan/savings-plan-compute-overview)
- [Cosmos DB reserved capacity](https://learn.microsoft.com/azure/cosmos-db/reserved-capacity)
- [SQL Database reserved capacity](https://learn.microsoft.com/azure/azure-sql/database/reserved-capacity-overview)
- [Azure Advisor cost recommendations](https://learn.microsoft.com/azure/advisor/advisor-cost-recommendations)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-COST-RI-001">WAF-COST-RI-001</a></td><td>Recommended</td><td>Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months</td></tr>
<tr><td><a href="#WAF-COST-RI-002">WAF-COST-RI-002</a></td><td>Recommended</td><td>Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type</td></tr>
<tr><td><a href="#WAF-COST-RI-003">WAF-COST-RI-003</a></td><td>Recommended</td><td>Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption</td></tr>
<tr><td><a href="#WAF-COST-RI-004">WAF-COST-RI-004</a></td><td>Recommended</td><td>Recommend SQL Database reserved capacity for production vCore databases with stable utilization</td></tr>
</tbody>
</table>

<hr />

## WAF-COST-RI-001
Recommend Azure Reserved VM Instances for production workloads with stable, predictable compute usage over 12+ months

**Severity:** Recommended  
**Rationale:** 1-year reservations save 30-40% over pay-as-you-go; 3-year reservations save 55-65%. Only applicable to stable production workloads  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.Compute/virtualMachines
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Web/sites
- Microsoft.ContainerService/managedClusters
- Microsoft.Cache/redis
- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-COST-RI-002
Recommend Azure Savings Plans for compute when workloads may change VM size, region, or service type

**Severity:** Recommended  
**Rationale:** Savings Plans provide 15-25% savings with flexibility to change compute type, unlike reservations which are locked to a specific VM size and region  
**Agents:** `cost-analyst, cloud-architect, project-manager`

### Targets

- Microsoft.Compute/virtualMachines
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Web/sites
- Microsoft.ContainerService/managedClusters
- Microsoft.Cache/redis
- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-COST-RI-003
Recommend Cosmos DB reserved capacity for production workloads with predictable RU/s consumption

**Severity:** Recommended  
**Rationale:** Cosmos DB 1-year reserved capacity saves ~20% on provisioned throughput; 3-year saves ~30%. Only for provisioned (not serverless) accounts  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Web/sites
- Microsoft.ContainerService/managedClusters
- Microsoft.Cache/redis
- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-COST-RI-004
Recommend SQL Database reserved capacity for production vCore databases with stable utilization

**Severity:** Recommended  
**Rationale:** SQL reserved capacity saves ~30-40% on provisioned vCore compute (not serverless). Only for databases with consistent CPU usage  
**Agents:** `cost-analyst, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Web/sites
- Microsoft.ContainerService/managedClusters
- Microsoft.Cache/redis
- Microsoft.DBforPostgreSQL/flexibleServers

<hr />
