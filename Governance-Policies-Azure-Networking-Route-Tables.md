# Route Tables
Governance policies for Route Tables

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Forced tunneling via Azure Firewall</td><td>Route table with 0.0.0.0/0 route to Azure Firewall private IP</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not create overlapping routes with different next-hops</td><td>Use most-specific prefix matching and validate route precedence</td></tr>
<tr><td>Do not use the None next-hop type to silently drop traffic without logging</td><td>Route to a firewall that logs dropped traffic for audit purposes</td></tr>
</tbody>
</table>

### References

- [Virtual network traffic routing](https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview)
- [Route table tutorial](https://learn.microsoft.com/azure/virtual-network/tutorial-create-route-table-portal)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-UDR-001">AZ-UDR-001</a></td><td>Required</td><td>Disable BGP route propagation on subnets with forced tunneling to an NVA or firewall</td></tr>
<tr><td><a href="#AZ-UDR-002">AZ-UDR-002</a></td><td>Required</td><td>Define explicit routes with valid next-hop types and addresses</td></tr>
<tr><td><a href="#AZ-UDR-003">AZ-UDR-003</a></td><td>Recommended</td><td>Associate route tables with subnets explicitly in the subnet resource</td></tr>
<tr><td><a href="#AZ-UDR-004">AZ-UDR-004</a></td><td>Recommended</td><td>Document all custom routes and their purpose with tags</td></tr>
</tbody>
</table>

<hr />

## AZ-UDR-001
Disable BGP route propagation on subnets with forced tunneling to an NVA or firewall

**Severity:** Required  
**Rationale:** BGP propagation can override UDR next-hops and bypass security inspection  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/routeTables

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/virtualNetworks/subnets</td><td>snet-workload</td><td>Associate route table with target subnets</td></tr>
<tr><td>Microsoft.Network/azureFirewalls</td><td>azurefirewalls</td><td>Next-hop target for forced tunneling</td></tr>
</tbody>
</table>

<hr />

## AZ-UDR-002
Define explicit routes with valid next-hop types and addresses

**Severity:** Required  
**Rationale:** Invalid or missing next-hop addresses cause traffic black-holes  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/routeTables

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/routeTables</td><td>rt-default</td><td>Parent route table</td></tr>
</tbody>
</table>

<hr />

## AZ-UDR-003
Associate route tables with subnets explicitly in the subnet resource

**Severity:** Recommended  
**Rationale:** Unassociated route tables have no effect on traffic flow  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/routeTables

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/networkSecurityGroups</td><td>nsg-resource</td><td>Always pair UDR with NSG</td></tr>
</tbody>
</table>

<hr />

## AZ-UDR-004
Document all custom routes and their purpose with tags

**Severity:** Recommended  
**Rationale:** Route tables can create complex traffic flows that are hard to debug without documentation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/routeTables

<hr />
