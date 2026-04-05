# Expressroute
Governance policies for Expressroute

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| ExpressRoute circuit with private peering and gateway | Premium ExpressRoute circuit with private peering and zone-redundant gateway |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use ExpressRoute without a redundant circuit or VPN failover | Configure a secondary ExpressRoute circuit or S2S VPN as backup |
| Do not expose ExpressRoute service keys in source control | Store service keys in Key Vault and reference via secure parameters |

### References

- [ExpressRoute documentation](https://learn.microsoft.com/azure/expressroute/expressroute-introduction)
- [ExpressRoute high availability](https://learn.microsoft.com/azure/expressroute/designing-for-high-availability-with-expressroute)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-ER-001](#AZ-ER-001)</span> | Required | Deploy ExpressRoute circuit with Premium tier for cross-region connectivity or large route tables |
| <span style="text-wrap:nowrap;">[AZ-ER-002](#AZ-ER-002)</span> | Required | Deploy ExpressRoute Gateway with ErGw2AZ or higher SKU for zone redundancy |
| <span style="text-wrap:nowrap;">[AZ-ER-003](#AZ-ER-003)</span> | Required | Configure private peering with BFD enabled for fast failover |
| <span style="text-wrap:nowrap;">[AZ-ER-004](#AZ-ER-004)</span> | Recommended | Enable diagnostic settings for ExpressRoute circuit and gateway |

<hr />

## AZ-ER-001
Deploy ExpressRoute circuit with Premium tier for cross-region connectivity or large route tables

**Severity:** Required  
**Rationale:** Standard tier limits to 4000 routes and single geopolitical region; Premium required for global reach  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/expressRouteCircuits

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworkGateways</span> | <span style="text-wrap:nowrap;">ergw</span> | ExpressRoute gateway with ErGw2AZ or higher |
| <span style="text-wrap:nowrap;">Microsoft.Network/connections</span> | <span style="text-wrap:nowrap;">erc-connection</span> | ExpressRoute connection to gateway |
| <span style="text-wrap:nowrap;">Microsoft.Network/expressRouteCircuits/peerings</span> | <span style="text-wrap:nowrap;">private-peering</span> | Private peering configuration |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Route logs to Log Analytics |

<hr />

## AZ-ER-002
Deploy ExpressRoute Gateway with ErGw2AZ or higher SKU for zone redundancy

**Severity:** Required  
**Rationale:** AZ SKUs provide zone redundancy; ErGw1Az has limited throughput for production workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/expressRouteCircuits

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/publicIPAddresses</span> | <span style="text-wrap:nowrap;">pip-gw</span> | Standard SKU static for ER gateway |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks/subnets</span> | <span style="text-wrap:nowrap;">GatewaySubnet</span> | GatewaySubnet with /27 or larger |

<hr />

## AZ-ER-003
Configure private peering with BFD enabled for fast failover

**Severity:** Required  
**Rationale:** BFD detects link failures in sub-second intervals vs BGP hold timer defaults of 180 seconds  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/expressRouteCircuits

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/expressRouteCircuits</span> | <span style="text-wrap:nowrap;">erc</span> | Parent circuit |

<hr />

## AZ-ER-004
Enable diagnostic settings for ExpressRoute circuit and gateway

**Severity:** Recommended  
**Rationale:** Monitor BGP route advertisements, circuit availability, and throughput metrics  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/expressRouteCircuits

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace |

<hr />
