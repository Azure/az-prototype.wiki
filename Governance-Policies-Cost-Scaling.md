# Scaling
Governance policies for Scaling

**Domain:** `cost`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Environment-aware autoscale configuration</td><td>Dev/POC uses aggressive scale-down with low maximums; production uses higher minimums with zone-redundant capacity</td></tr>
<tr><td>Spot VM cost optimization</td><td>Use spot VMs for interruptible workloads in dev/POC to achieve up to 90% cost savings</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy compute resources with fixed instance counts</td><td>Configure autoscale with appropriate min/max and metrics-based scaling rules</td></tr>
<tr><td>Do not use the same scale configuration for dev and production</td><td>Use lower minimums, lower maximums, and scale-to-zero where possible in dev</td></tr>
<tr><td>Do not scale on a single metric</td><td>Use CPU as the primary trigger; add memory, queue depth, or HTTP connections as secondary triggers</td></tr>
</tbody>
</table>

### References

- [Azure Autoscale overview](https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-overview)
- [Container Apps scaling](https://learn.microsoft.com/azure/container-apps/scale-app)
- [AKS cluster autoscaler](https://learn.microsoft.com/azure/aks/cluster-autoscaler)
- [Cosmos DB autoscale throughput](https://learn.microsoft.com/azure/cosmos-db/provision-throughput-autoscale)
- [SQL elastic pools](https://learn.microsoft.com/azure/azure-sql/database/elastic-pool-overview)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-COST-SCALE-001">WAF-COST-SCALE-001</a></td><td>Required</td><td>Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods</td></tr>
<tr><td><a href="#WAF-COST-SCALE-002">WAF-COST-SCALE-002</a></td><td>Required</td><td>Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers</td></tr>
<tr><td><a href="#WAF-COST-SCALE-003">WAF-COST-SCALE-003</a></td><td>Required</td><td>Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads</td></tr>
<tr><td><a href="#WAF-COST-SCALE-004">WAF-COST-SCALE-004</a></td><td>Required</td><td>Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads</td></tr>
<tr><td><a href="#WAF-COST-SCALE-005">WAF-COST-SCALE-005</a></td><td>Required</td><td>Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production</td></tr>
</tbody>
</table>

<hr />

## WAF-COST-SCALE-001
Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods

**Severity:** Required  
**Rationale:** Autoscale prevents both over-provisioning (cost waste) and under-provisioning (performance degradation). Cooldown prevents flapping  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Compute/virtualMachines
- Microsoft.Compute/virtualMachineScaleSets
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Sql/servers/databases
- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-SCALE-002
Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers

**Severity:** Required  
**Rationale:** Container Apps scaling is per-app; proper configuration prevents idle costs in dev and ensures availability in production  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Compute/virtualMachines
- Microsoft.Compute/virtualMachineScaleSets
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Sql/servers/databases
- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-SCALE-003
Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads

**Severity:** Required  
**Rationale:** VMSS without autoscale runs at fixed capacity; autoscale adapts to demand and reduces off-hours costs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Compute/virtualMachines
- Microsoft.Compute/virtualMachineScaleSets
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Sql/servers/databases
- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-SCALE-004
Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads

**Severity:** Required  
**Rationale:** Database scaling directly impacts both cost and performance; autoscale prevents over-provisioning while handling spikes  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Compute/virtualMachines
- Microsoft.Compute/virtualMachineScaleSets
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Sql/servers/databases
- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-SCALE-005
Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production

**Severity:** Required  
**Rationale:** AKS cluster autoscaler adjusts node count automatically; spot VMs provide up to 90% savings for interruptible workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Compute/virtualMachines
- Microsoft.Compute/virtualMachineScaleSets
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Sql/servers/databases
- Microsoft.ContainerService/managedClusters

<hr />
