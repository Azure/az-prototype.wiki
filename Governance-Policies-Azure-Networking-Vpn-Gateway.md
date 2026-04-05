# Vpn Gateway
Governance policies for Vpn Gateway

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Active-active VPN Gateway with custom IPsec</td><td>Zone-redundant VPN Gateway with BGP, active-active, and strong IPsec policy</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy a single-instance VPN Gateway for production</td><td>Use active-active configuration with two public IPs for high availability</td></tr>
<tr><td>Do not store VPN shared keys in plain text in source control</td><td>Use Key Vault references or secure parameters for shared keys</td></tr>
</tbody>
</table>

### References

- [VPN Gateway documentation](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpngateways)
- [IPsec/IKE policy for VPN](https://learn.microsoft.com/azure/vpn-gateway/ipsec-ike-policy-howto)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-VPN-001">AZ-VPN-001</a></td><td>Required</td><td>Deploy VPN Gateway with VpnGw2AZ or higher SKU for zone redundancy</td></tr>
<tr><td><a href="#AZ-VPN-002">AZ-VPN-002</a></td><td>Required</td><td>Use IKEv2 with custom IPsec/IKE policy for site-to-site connections</td></tr>
<tr><td><a href="#AZ-VPN-003">AZ-VPN-003</a></td><td>Required</td><td>Deploy GatewaySubnet with /27 or larger prefix for VPN Gateway</td></tr>
<tr><td><a href="#AZ-VPN-004">AZ-VPN-004</a></td><td>Recommended</td><td>Enable diagnostic settings for VPN Gateway tunnel and route logs</td></tr>
</tbody>
</table>

<hr />

## AZ-VPN-001
Deploy VPN Gateway with VpnGw2AZ or higher SKU for zone redundancy

**Severity:** Required  
**Rationale:** AZ SKUs provide availability zone support; VpnGw1 lacks zone redundancy and has limited bandwidth  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/virtualNetworkGateways

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/publicIPAddresses</td><td>pip-resource</td><td>Two Standard SKU static IPs for active-active</td></tr>
<tr><td>Microsoft.Network/virtualNetworks/subnets</td><td>GatewaySubnet</td><td>GatewaySubnet with /27 or larger</td></tr>
<tr><td>Microsoft.Network/localNetworkGateways</td><td>lgw-onprem</td><td>On-premises network definition</td></tr>
<tr><td>Microsoft.Network/connections</td><td>s2s-connection</td><td>Site-to-site connection resource</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-udr</td><td>Route logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-VPN-002
Use IKEv2 with custom IPsec/IKE policy for site-to-site connections

**Severity:** Required  
**Rationale:** Default policies use weaker algorithms; custom policies enforce strong encryption  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/virtualNetworkGateways

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/virtualNetworkGateways</td><td>vpngw</td><td>VPN gateway</td></tr>
<tr><td>Microsoft.Network/localNetworkGateways</td><td>lgw-onprem</td><td>On-premises gateway</td></tr>
</tbody>
</table>

<hr />

## AZ-VPN-003
Deploy GatewaySubnet with /27 or larger prefix for VPN Gateway

**Severity:** Required  
**Rationale:** VPN Gateway requires a dedicated GatewaySubnet; /27 allows for future growth and active-active  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/virtualNetworkGateways

<hr />

## AZ-VPN-004
Enable diagnostic settings for VPN Gateway tunnel and route logs

**Severity:** Recommended  
**Rationale:** Tunnel diagnostics are critical for troubleshooting connectivity and monitoring BGP sessions  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/virtualNetworkGateways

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
