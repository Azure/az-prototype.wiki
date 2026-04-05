# Vpn Gateway
Governance policies for Vpn Gateway

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| Active-active VPN Gateway with custom IPsec | Zone-redundant VPN Gateway with BGP, active-active, and strong IPsec policy |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy a single-instance VPN Gateway for production | Use active-active configuration with two public IPs for high availability |
| Do not store VPN shared keys in plain text in source control | Use Key Vault references or secure parameters for shared keys |

### References

- [VPN Gateway documentation](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpngateways)
- [IPsec/IKE policy for VPN](https://learn.microsoft.com/azure/vpn-gateway/ipsec-ike-policy-howto)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-VPN-001](#AZ-VPN-001)</span> | Required | Deploy VPN Gateway with VpnGw2AZ or higher SKU for zone redundancy |
| <span style="text-wrap:nowrap;">[AZ-VPN-002](#AZ-VPN-002)</span> | Required | Use IKEv2 with custom IPsec/IKE policy for site-to-site connections |
| <span style="text-wrap:nowrap;">[AZ-VPN-003](#AZ-VPN-003)</span> | Required | Deploy GatewaySubnet with /27 or larger prefix for VPN Gateway |
| <span style="text-wrap:nowrap;">[AZ-VPN-004](#AZ-VPN-004)</span> | Recommended | Enable diagnostic settings for VPN Gateway tunnel and route logs |

<hr />

## AZ-VPN-001
Deploy VPN Gateway with VpnGw2AZ or higher SKU for zone redundancy

**Severity:** Required  
**Rationale:** AZ SKUs provide availability zone support; VpnGw1 lacks zone redundancy and has limited bandwidth  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/virtualNetworkGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/publicIPAddresses</span> | <span style="text-wrap:nowrap;">pip-resource</span> | Two Standard SKU static IPs for active-active |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks/subnets</span> | <span style="text-wrap:nowrap;">GatewaySubnet</span> | GatewaySubnet with /27 or larger |
| <span style="text-wrap:nowrap;">Microsoft.Network/localNetworkGateways</span> | <span style="text-wrap:nowrap;">lgw-onprem</span> | On-premises network definition |
| <span style="text-wrap:nowrap;">Microsoft.Network/connections</span> | <span style="text-wrap:nowrap;">s2s-connection</span> | Site-to-site connection resource |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Route logs to Log Analytics |

<hr />

## AZ-VPN-002
Use IKEv2 with custom IPsec/IKE policy for site-to-site connections

**Severity:** Required  
**Rationale:** Default policies use weaker algorithms; custom policies enforce strong encryption  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/virtualNetworkGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworkGateways</span> | <span style="text-wrap:nowrap;">vpngw</span> | VPN gateway |
| <span style="text-wrap:nowrap;">Microsoft.Network/localNetworkGateways</span> | <span style="text-wrap:nowrap;">lgw-onprem</span> | On-premises gateway |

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

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace |

<hr />
