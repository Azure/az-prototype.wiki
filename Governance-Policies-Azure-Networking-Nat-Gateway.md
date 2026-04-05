# Nat Gateway
Governance policies for Nat Gateway

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>NAT Gateway with zone-redundant public IP</td><td>Standard NAT Gateway associated with a zone-redundant static public IP and subnet</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not rely on default outbound access for internet connectivity</td><td>Use NAT Gateway for deterministic, scalable outbound SNAT</td></tr>
<tr><td>Do not attach multiple NAT Gateways to the same subnet</td><td>Use a single NAT Gateway with multiple public IPs for scale</td></tr>
</tbody>
</table>

### References

- [Azure NAT Gateway documentation](https://learn.microsoft.com/azure/nat-gateway/nat-overview)
- [NAT Gateway metrics and alerts](https://learn.microsoft.com/azure/nat-gateway/nat-metrics)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-NAT-001">AZ-NAT-001</a></td><td>Required</td><td>Use Standard SKU for NAT Gateway with zone-redundant public IP</td></tr>
<tr><td><a href="#AZ-NAT-002">AZ-NAT-002</a></td><td>Required</td><td>Associate NAT Gateway with a Standard SKU static public IP address</td></tr>
<tr><td><a href="#AZ-NAT-003">AZ-NAT-003</a></td><td>Recommended</td><td>Associate NAT Gateway with private subnets for controlled outbound connectivity</td></tr>
<tr><td><a href="#AZ-NAT-004">AZ-NAT-004</a></td><td>Recommended</td><td>Enable diagnostic settings for NAT Gateway metrics</td></tr>
</tbody>
</table>

<hr />

## AZ-NAT-001
Use Standard SKU for NAT Gateway with zone-redundant public IP

**Severity:** Required  
**Rationale:** Standard SKU is the only supported SKU; zone redundancy ensures high availability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/natGateways

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/publicIPAddresses</td><td>pip-resource</td><td>Standard SKU, static allocation, zone-redundant</td></tr>
<tr><td>Microsoft.Network/virtualNetworks/subnets</td><td>snet-nat</td><td>Associate NAT gateway with subnet</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-metrics</td><td>Route metrics to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-NAT-002
Associate NAT Gateway with a Standard SKU static public IP address

**Severity:** Required  
**Rationale:** NAT Gateway only works with Standard SKU static public IPs; dynamic allocation is not supported  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/natGateways

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/natGateways</td><td>nat-gw</td><td>Parent NAT gateway resource</td></tr>
</tbody>
</table>

<hr />

## AZ-NAT-003
Associate NAT Gateway with private subnets for controlled outbound connectivity

**Severity:** Recommended  
**Rationale:** Subnets without NAT Gateway or other outbound mechanism lose internet access when default outbound is retired  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/natGateways

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/networkSecurityGroups</td><td>nsg-resource</td><td>NSG on subnet for inbound filtering</td></tr>
</tbody>
</table>

<hr />

## AZ-NAT-004
Enable diagnostic settings for NAT Gateway metrics

**Severity:** Recommended  
**Rationale:** Monitor SNAT port utilization, packet counts, and dropped packets for capacity planning  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/natGateways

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
