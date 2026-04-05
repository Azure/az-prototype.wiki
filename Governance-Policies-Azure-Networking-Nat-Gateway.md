# Nat Gateway
Governance policies for Nat Gateway

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| NAT Gateway with zone-redundant public IP | Standard NAT Gateway associated with a zone-redundant static public IP and subnet |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not rely on default outbound access for internet connectivity | Use NAT Gateway for deterministic, scalable outbound SNAT |
| Do not attach multiple NAT Gateways to the same subnet | Use a single NAT Gateway with multiple public IPs for scale |

### References

- [Azure NAT Gateway documentation](https://learn.microsoft.com/azure/nat-gateway/nat-overview)
- [NAT Gateway metrics and alerts](https://learn.microsoft.com/azure/nat-gateway/nat-metrics)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-NAT-001](#AZ-NAT-001)</span> | Required | Use Standard SKU for NAT Gateway with zone-redundant public IP |
| <span style="text-wrap:nowrap;">[AZ-NAT-002](#AZ-NAT-002)</span> | Required | Associate NAT Gateway with a Standard SKU static public IP address |
| <span style="text-wrap:nowrap;">[AZ-NAT-003](#AZ-NAT-003)</span> | Recommended | Associate NAT Gateway with private subnets for controlled outbound connectivity |
| <span style="text-wrap:nowrap;">[AZ-NAT-004](#AZ-NAT-004)</span> | Recommended | Enable diagnostic settings for NAT Gateway metrics |

<hr />

## AZ-NAT-001
Use Standard SKU for NAT Gateway with zone-redundant public IP

**Severity:** Required  
**Rationale:** Standard SKU is the only supported SKU; zone redundancy ensures high availability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/natGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/publicIPAddresses</span> | <span style="text-wrap:nowrap;">pip-resource</span> | Standard SKU, static allocation, zone-redundant |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks/subnets</span> | <span style="text-wrap:nowrap;">snet-nat</span> | Associate NAT gateway with subnet |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-metrics</span> | Route metrics to Log Analytics |

<hr />

## AZ-NAT-002
Associate NAT Gateway with a Standard SKU static public IP address

**Severity:** Required  
**Rationale:** NAT Gateway only works with Standard SKU static public IPs; dynamic allocation is not supported  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/natGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/natGateways</span> | <span style="text-wrap:nowrap;">nat-gw</span> | Parent NAT gateway resource |

<hr />

## AZ-NAT-003
Associate NAT Gateway with private subnets for controlled outbound connectivity

**Severity:** Recommended  
**Rationale:** Subnets without NAT Gateway or other outbound mechanism lose internet access when default outbound is retired  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/natGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/networkSecurityGroups</span> | <span style="text-wrap:nowrap;">nsg-resource</span> | NSG on subnet for inbound filtering |

<hr />

## AZ-NAT-004
Enable diagnostic settings for NAT Gateway metrics

**Severity:** Recommended  
**Rationale:** Monitor SNAT port utilization, packet counts, and dropped packets for capacity planning  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/natGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace |

<hr />
