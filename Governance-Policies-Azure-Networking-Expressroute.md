# Expressroute
Governance policies for Expressroute

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>ExpressRoute circuit with private peering and gateway</td><td>Premium ExpressRoute circuit with private peering and zone-redundant gateway</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use ExpressRoute without a redundant circuit or VPN failover</td><td>Configure a secondary ExpressRoute circuit or S2S VPN as backup</td></tr>
<tr><td>Do not expose ExpressRoute service keys in source control</td><td>Store service keys in Key Vault and reference via secure parameters</td></tr>
</tbody>
</table>

### References

- [ExpressRoute documentation](https://learn.microsoft.com/azure/expressroute/expressroute-introduction)
- [ExpressRoute high availability](https://learn.microsoft.com/azure/expressroute/designing-for-high-availability-with-expressroute)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-ER-001">AZ-ER-001</a></td><td>Required</td><td>Deploy ExpressRoute circuit with Premium tier for cross-region connectivity or large route tables</td></tr>
<tr><td><a href="#AZ-ER-002">AZ-ER-002</a></td><td>Required</td><td>Deploy ExpressRoute Gateway with ErGw2AZ or higher SKU for zone redundancy</td></tr>
<tr><td><a href="#AZ-ER-003">AZ-ER-003</a></td><td>Required</td><td>Configure private peering with BFD enabled for fast failover</td></tr>
<tr><td><a href="#AZ-ER-004">AZ-ER-004</a></td><td>Recommended</td><td>Enable diagnostic settings for ExpressRoute circuit and gateway</td></tr>
</tbody>
</table>

<hr />

## AZ-ER-001
Deploy ExpressRoute circuit with Premium tier for cross-region connectivity or large route tables

**Severity:** Required  
**Rationale:** Standard tier limits to 4000 routes and single geopolitical region; Premium required for global reach  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/expressRouteCircuits

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/virtualNetworkGateways</td><td>ergw</td><td>ExpressRoute gateway with ErGw2AZ or higher</td></tr>
<tr><td>Microsoft.Network/connections</td><td>erc-connection</td><td>ExpressRoute connection to gateway</td></tr>
<tr><td>Microsoft.Network/expressRouteCircuits/peerings</td><td>private-peering</td><td>Private peering configuration</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-udr</td><td>Route logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-ER-002
Deploy ExpressRoute Gateway with ErGw2AZ or higher SKU for zone redundancy

**Severity:** Required  
**Rationale:** AZ SKUs provide zone redundancy; ErGw1Az has limited throughput for production workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/expressRouteCircuits

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/publicIPAddresses</td><td>pip-gw</td><td>Standard SKU static for ER gateway</td></tr>
<tr><td>Microsoft.Network/virtualNetworks/subnets</td><td>GatewaySubnet</td><td>GatewaySubnet with /27 or larger</td></tr>
</tbody>
</table>

<hr />

## AZ-ER-003
Configure private peering with BFD enabled for fast failover

**Severity:** Required  
**Rationale:** BFD detects link failures in sub-second intervals vs BGP hold timer defaults of 180 seconds  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/expressRouteCircuits

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/expressRouteCircuits</td><td>erc</td><td>Parent circuit</td></tr>
</tbody>
</table>

<hr />

## AZ-ER-004
Enable diagnostic settings for ExpressRoute circuit and gateway

**Severity:** Recommended  
**Rationale:** Monitor BGP route advertisements, circuit availability, and throughput metrics  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/expressRouteCircuits

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace</td></tr>
</tbody>
</table>

<hr />
