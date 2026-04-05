# Route Tables
Governance policies for Route Tables

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| Forced tunneling via Azure Firewall | Route table with 0.0.0.0/0 route to Azure Firewall private IP |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not create overlapping routes with different next-hops | Use most-specific prefix matching and validate route precedence |
| Do not use the None next-hop type to silently drop traffic without logging | Route to a firewall that logs dropped traffic for audit purposes |

### References

- [Virtual network traffic routing](https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview)
- [Route table tutorial](https://learn.microsoft.com/azure/virtual-network/tutorial-create-route-table-portal)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-UDR-001](#AZ-UDR-001)</span> | Required | Disable BGP route propagation on subnets with forced tunneling to an NVA or firewall |
| <span style="text-wrap:nowrap;">[AZ-UDR-002](#AZ-UDR-002)</span> | Required | Define explicit routes with valid next-hop types and addresses |
| <span style="text-wrap:nowrap;">[AZ-UDR-003](#AZ-UDR-003)</span> | Recommended | Associate route tables with subnets explicitly in the subnet resource |
| <span style="text-wrap:nowrap;">[AZ-UDR-004](#AZ-UDR-004)</span> | Recommended | Document all custom routes and their purpose with tags |

<hr />

## AZ-UDR-001
Disable BGP route propagation on subnets with forced tunneling to an NVA or firewall

**Severity:** Required  
**Rationale:** BGP propagation can override UDR next-hops and bypass security inspection  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/routeTables

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks/subnets</span> | <span style="text-wrap:nowrap;">snet-workload</span> | Associate route table with target subnets |
| <span style="text-wrap:nowrap;">Microsoft.Network/azureFirewalls</span> | <span style="text-wrap:nowrap;">azurefirewalls</span> | Next-hop target for forced tunneling |

<hr />

## AZ-UDR-002
Define explicit routes with valid next-hop types and addresses

**Severity:** Required  
**Rationale:** Invalid or missing next-hop addresses cause traffic black-holes  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/routeTables

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/routeTables</span> | <span style="text-wrap:nowrap;">rt-default</span> | Parent route table |

<hr />

## AZ-UDR-003
Associate route tables with subnets explicitly in the subnet resource

**Severity:** Recommended  
**Rationale:** Unassociated route tables have no effect on traffic flow  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/routeTables

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/networkSecurityGroups</span> | <span style="text-wrap:nowrap;">nsg-resource</span> | Always pair UDR with NSG |

<hr />

## AZ-UDR-004
Document all custom routes and their purpose with tags

**Severity:** Recommended  
**Rationale:** Route tables can create complex traffic flows that are hard to debug without documentation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/routeTables

<hr />
