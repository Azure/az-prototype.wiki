# Network Interface
Governance policies for Network Interface

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Network interface with NSG and accelerated networking</td><td>Production NIC with mandatory NSG, no public IP, and accelerated networking</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy NICs without a Network Security Group</td><td>Always associate an NSG with every NIC or its subnet</td></tr>
<tr><td>Do not assign public IP addresses to NICs</td><td>Use Azure Bastion for management and internal load balancers for application access</td></tr>
</tbody>
</table>

### References

- [Network interface overview](https://learn.microsoft.com/azure/virtual-network/virtual-network-network-interface)
- [Accelerated networking](https://learn.microsoft.com/azure/virtual-network/accelerated-networking-overview)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-NIC-001">AZ-NIC-001</a></td><td>Required</td><td>Associate every NIC with a Network Security Group</td></tr>
<tr><td><a href="#AZ-NIC-002">AZ-NIC-002</a></td><td>Required</td><td>Do not assign public IP addresses directly to network interfaces</td></tr>
<tr><td><a href="#AZ-NIC-003">AZ-NIC-003</a></td><td>Recommended</td><td>Enable accelerated networking on supported VM sizes</td></tr>
<tr><td><a href="#AZ-NIC-004">AZ-NIC-004</a></td><td>Recommended</td><td>Use static private IP allocation for infrastructure VMs (domain controllers, DNS servers)</td></tr>
</tbody>
</table>

<hr />

## AZ-NIC-001
Associate every NIC with a Network Security Group

**Severity:** Required  
**Rationale:** NICs without NSGs allow all inbound and outbound traffic by default  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/networkInterfaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/networkSecurityGroups</td><td>nsg-resource</td><td>NSG with least-privilege rules</td></tr>
<tr><td>Microsoft.Network/virtualNetworks/subnets</td><td>snet-resource</td><td>Target subnet</td></tr>
</tbody>
</table>

<hr />

## AZ-NIC-002
Do not assign public IP addresses directly to network interfaces

**Severity:** Required  
**Rationale:** Direct public IP assignment bypasses centralized ingress controls and exposes the VM to the internet  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Network/networkInterfaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/bastionHosts</td><td>bas-mgmt</td><td>For management access instead of public IPs</td></tr>
<tr><td>Microsoft.Network/loadBalancers</td><td>lb</td><td>For application traffic instead of public IPs</td></tr>
</tbody>
</table>

<hr />

## AZ-NIC-003
Enable accelerated networking on supported VM sizes

**Severity:** Recommended  
**Rationale:** Accelerated networking provides up to 30Gbps throughput and lower latency via SR-IOV  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/networkInterfaces

<hr />

## AZ-NIC-004
Use static private IP allocation for infrastructure VMs (domain controllers, DNS servers)

**Severity:** Recommended  
**Rationale:** Dynamic IPs can change on deallocation, breaking dependent services  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/networkInterfaces

<hr />
