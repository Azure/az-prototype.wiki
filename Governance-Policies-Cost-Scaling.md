# Scaling
Governance policies for Scaling

**Domain:** `cost`

### Patterns

| Name | Description |
| ---- | ----------- |
| Environment-aware autoscale configuration | Dev/POC uses aggressive scale-down with low maximums; production uses higher minimums with zone-redundant capacity |
| Spot VM cost optimization | Use spot VMs for interruptible workloads in dev/POC to achieve up to 90% cost savings |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy compute resources with fixed instance counts | Configure autoscale with appropriate min/max and metrics-based scaling rules |
| Do not use the same scale configuration for dev and production | Use lower minimums, lower maximums, and scale-to-zero where possible in dev |
| Do not scale on a single metric | Use CPU as the primary trigger; add memory, queue depth, or HTTP connections as secondary triggers |

### References

- [Azure Autoscale overview](https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-overview)
- [Container Apps scaling](https://learn.microsoft.com/azure/container-apps/scale-app)
- [AKS cluster autoscaler](https://learn.microsoft.com/azure/aks/cluster-autoscaler)
- [Cosmos DB autoscale throughput](https://learn.microsoft.com/azure/cosmos-db/provision-throughput-autoscale)
- [SQL elastic pools](https://learn.microsoft.com/azure/azure-sql/database/elastic-pool-overview)

<hr />

### Checks (35)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-001](#WAF-COST-SCALE-001)</span> | Required | Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-001](#WAF-COST-SCALE-001)</span> | Required | Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-001](#WAF-COST-SCALE-001)</span> | Required | Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-001](#WAF-COST-SCALE-001)</span> | Required | Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-001](#WAF-COST-SCALE-001)</span> | Required | Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-001](#WAF-COST-SCALE-001)</span> | Required | Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-001](#WAF-COST-SCALE-001)</span> | Required | Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-002](#WAF-COST-SCALE-002)</span> | Required | Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-002](#WAF-COST-SCALE-002)</span> | Required | Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-002](#WAF-COST-SCALE-002)</span> | Required | Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-002](#WAF-COST-SCALE-002)</span> | Required | Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-002](#WAF-COST-SCALE-002)</span> | Required | Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-002](#WAF-COST-SCALE-002)</span> | Required | Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-002](#WAF-COST-SCALE-002)</span> | Required | Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-003](#WAF-COST-SCALE-003)</span> | Required | Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-003](#WAF-COST-SCALE-003)</span> | Required | Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-003](#WAF-COST-SCALE-003)</span> | Required | Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-003](#WAF-COST-SCALE-003)</span> | Required | Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-003](#WAF-COST-SCALE-003)</span> | Required | Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-003](#WAF-COST-SCALE-003)</span> | Required | Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-003](#WAF-COST-SCALE-003)</span> | Required | Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-004](#WAF-COST-SCALE-004)</span> | Required | Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-004](#WAF-COST-SCALE-004)</span> | Required | Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-004](#WAF-COST-SCALE-004)</span> | Required | Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-004](#WAF-COST-SCALE-004)</span> | Required | Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-004](#WAF-COST-SCALE-004)</span> | Required | Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-004](#WAF-COST-SCALE-004)</span> | Required | Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-004](#WAF-COST-SCALE-004)</span> | Required | Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-005](#WAF-COST-SCALE-005)</span> | Required | Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-005](#WAF-COST-SCALE-005)</span> | Required | Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-005](#WAF-COST-SCALE-005)</span> | Required | Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-005](#WAF-COST-SCALE-005)</span> | Required | Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-005](#WAF-COST-SCALE-005)</span> | Required | Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-005](#WAF-COST-SCALE-005)</span> | Required | Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production |
| <span style="text-wrap:nowrap;">[WAF-COST-SCALE-005](#WAF-COST-SCALE-005)</span> | Required | Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production |

<hr />

## WAF-COST-SCALE-001
Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods

**Severity:** Required  
**Rationale:** Autoscale prevents both over-provisioning (cost waste) and under-provisioning (performance degradation). Cooldown prevents flapping  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-COST-SCALE-001
Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods

**Severity:** Required  
**Rationale:** Autoscale prevents both over-provisioning (cost waste) and under-provisioning (performance degradation). Cooldown prevents flapping  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-COST-SCALE-001
Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods

**Severity:** Required  
**Rationale:** Autoscale prevents both over-provisioning (cost waste) and under-provisioning (performance degradation). Cooldown prevents flapping  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-SCALE-001
Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods

**Severity:** Required  
**Rationale:** Autoscale prevents both over-provisioning (cost waste) and under-provisioning (performance degradation). Cooldown prevents flapping  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

<hr />

## WAF-COST-SCALE-001
Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods

**Severity:** Required  
**Rationale:** Autoscale prevents both over-provisioning (cost waste) and under-provisioning (performance degradation). Cooldown prevents flapping  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-COST-SCALE-001
Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods

**Severity:** Required  
**Rationale:** Autoscale prevents both over-provisioning (cost waste) and under-provisioning (performance degradation). Cooldown prevents flapping  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-COST-SCALE-001
Configure App Service autoscale with CPU-based rules — scale out at >70%, scale in at <30%, with cooldown periods

**Severity:** Required  
**Rationale:** Autoscale prevents both over-provisioning (cost waste) and under-provisioning (performance degradation). Cooldown prevents flapping  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-SCALE-002
Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers

**Severity:** Required  
**Rationale:** Container Apps scaling is per-app; proper configuration prevents idle costs in dev and ensures availability in production  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-COST-SCALE-002
Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers

**Severity:** Required  
**Rationale:** Container Apps scaling is per-app; proper configuration prevents idle costs in dev and ensures availability in production  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-COST-SCALE-002
Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers

**Severity:** Required  
**Rationale:** Container Apps scaling is per-app; proper configuration prevents idle costs in dev and ensures availability in production  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-SCALE-002
Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers

**Severity:** Required  
**Rationale:** Container Apps scaling is per-app; proper configuration prevents idle costs in dev and ensures availability in production  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

<hr />

## WAF-COST-SCALE-002
Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers

**Severity:** Required  
**Rationale:** Container Apps scaling is per-app; proper configuration prevents idle costs in dev and ensures availability in production  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-COST-SCALE-002
Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers

**Severity:** Required  
**Rationale:** Container Apps scaling is per-app; proper configuration prevents idle costs in dev and ensures availability in production  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-COST-SCALE-002
Configure Container Apps scaling rules with appropriate min/max replicas and HTTP/custom scaling triggers

**Severity:** Required  
**Rationale:** Container Apps scaling is per-app; proper configuration prevents idle costs in dev and ensures availability in production  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-SCALE-003
Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads

**Severity:** Required  
**Rationale:** VMSS without autoscale runs at fixed capacity; autoscale adapts to demand and reduces off-hours costs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-COST-SCALE-003
Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads

**Severity:** Required  
**Rationale:** VMSS without autoscale runs at fixed capacity; autoscale adapts to demand and reduces off-hours costs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-COST-SCALE-003
Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads

**Severity:** Required  
**Rationale:** VMSS without autoscale runs at fixed capacity; autoscale adapts to demand and reduces off-hours costs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-SCALE-003
Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads

**Severity:** Required  
**Rationale:** VMSS without autoscale runs at fixed capacity; autoscale adapts to demand and reduces off-hours costs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

<hr />

## WAF-COST-SCALE-003
Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads

**Severity:** Required  
**Rationale:** VMSS without autoscale runs at fixed capacity; autoscale adapts to demand and reduces off-hours costs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-COST-SCALE-003
Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads

**Severity:** Required  
**Rationale:** VMSS without autoscale runs at fixed capacity; autoscale adapts to demand and reduces off-hours costs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-COST-SCALE-003
Configure VMSS autoscale profiles with CPU-based rules and scheduled profiles for predictable workloads

**Severity:** Required  
**Rationale:** VMSS without autoscale runs at fixed capacity; autoscale adapts to demand and reduces off-hours costs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-SCALE-004
Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads

**Severity:** Required  
**Rationale:** Database scaling directly impacts both cost and performance; autoscale prevents over-provisioning while handling spikes  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-COST-SCALE-004
Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads

**Severity:** Required  
**Rationale:** Database scaling directly impacts both cost and performance; autoscale prevents over-provisioning while handling spikes  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-COST-SCALE-004
Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads

**Severity:** Required  
**Rationale:** Database scaling directly impacts both cost and performance; autoscale prevents over-provisioning while handling spikes  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-SCALE-004
Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads

**Severity:** Required  
**Rationale:** Database scaling directly impacts both cost and performance; autoscale prevents over-provisioning while handling spikes  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

<hr />

## WAF-COST-SCALE-004
Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads

**Severity:** Required  
**Rationale:** Database scaling directly impacts both cost and performance; autoscale prevents over-provisioning while handling spikes  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-COST-SCALE-004
Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads

**Severity:** Required  
**Rationale:** Database scaling directly impacts both cost and performance; autoscale prevents over-provisioning while handling spikes  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-COST-SCALE-004
Configure database autoscale — Cosmos DB autoscale maxThroughput for production, SQL elastic pools for multi-database workloads

**Severity:** Required  
**Rationale:** Database scaling directly impacts both cost and performance; autoscale prevents over-provisioning while handling spikes  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-COST-SCALE-005
Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production

**Severity:** Required  
**Rationale:** AKS cluster autoscaler adjusts node count automatically; spot VMs provide up to 90% savings for interruptible workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-COST-SCALE-005
Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production

**Severity:** Required  
**Rationale:** AKS cluster autoscaler adjusts node count automatically; spot VMs provide up to 90% savings for interruptible workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-COST-SCALE-005
Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production

**Severity:** Required  
**Rationale:** AKS cluster autoscaler adjusts node count automatically; spot VMs provide up to 90% savings for interruptible workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-SCALE-005
Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production

**Severity:** Required  
**Rationale:** AKS cluster autoscaler adjusts node count automatically; spot VMs provide up to 90% savings for interruptible workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

<hr />

## WAF-COST-SCALE-005
Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production

**Severity:** Required  
**Rationale:** AKS cluster autoscaler adjusts node count automatically; spot VMs provide up to 90% savings for interruptible workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-COST-SCALE-005
Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production

**Severity:** Required  
**Rationale:** AKS cluster autoscaler adjusts node count automatically; spot VMs provide up to 90% savings for interruptible workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-COST-SCALE-005
Configure AKS cluster autoscaler with appropriate node pool settings — spot nodes for dev, on-demand for production

**Severity:** Required  
**Rationale:** AKS cluster autoscaler adjusts node count automatically; spot VMs provide up to 90% savings for interruptible workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />
