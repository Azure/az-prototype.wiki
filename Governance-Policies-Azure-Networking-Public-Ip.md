# Public Ip
Governance policies for Public Ip

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Standard zone-redundant public IP with DDoS diagnostics</td><td>Production-ready public IP with zone redundancy and DDoS monitoring</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use Basic SKU public IPs</td><td>Always use Standard SKU — Basic is being retired</td></tr>
<tr><td>Do not assign public IPs directly to virtual machines</td><td>Use Azure Bastion for management access and internal load balancers for application traffic</td></tr>
</tbody>
</table>

### References

- [Public IP address overview](https://learn.microsoft.com/azure/virtual-network/ip-services/public-ip-addresses)
- [Standard public IP migration](https://learn.microsoft.com/azure/virtual-network/ip-services/public-ip-basic-upgrade-guidance)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-PIP-001">AZ-PIP-001</a></td><td>Required</td><td>Deploy public IP addresses with Standard SKU and static allocation</td></tr>
<tr><td><a href="#AZ-PIP-002">AZ-PIP-002</a></td><td>Required</td><td>Deploy zone-redundant public IPs for production workloads</td></tr>
<tr><td><a href="#AZ-PIP-003">AZ-PIP-003</a></td><td>Recommended</td><td>Minimize the use of public IP addresses — prefer private endpoints and internal load balancers</td></tr>
<tr><td><a href="#AZ-PIP-004">AZ-PIP-004</a></td><td>Recommended</td><td>Enable diagnostic settings for public IP address DDoS and flow logs</td></tr>
</tbody>
</table>

<hr />

## AZ-PIP-001
Deploy public IP addresses with Standard SKU and static allocation

**Severity:** Required  
**Rationale:** Basic SKU is being retired; Standard SKU is zone-aware and required for Standard LB, NAT Gateway, and Bastion  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/publicIPAddresses

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/ddosProtectionPlans</td><td>ddos-plan</td><td>DDoS protection for production workloads</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-udr</td><td>Route logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-PIP-002
Deploy zone-redundant public IPs for production workloads

**Severity:** Required  
**Rationale:** Zone-redundant IPs survive zone failures; zonal IPs are pinned to a single zone  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/publicIPAddresses

<hr />

## AZ-PIP-003
Minimize the use of public IP addresses — prefer private endpoints and internal load balancers

**Severity:** Recommended  
**Rationale:** Every public IP is an attack surface; reduce exposure by using private connectivity  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Network/publicIPAddresses

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-service</td><td>Replace public endpoints</td></tr>
<tr><td>Microsoft.Network/loadBalancers</td><td>lb-internal</td><td>Internal LB instead of public</td></tr>
</tbody>
</table>

<hr />

## AZ-PIP-004
Enable diagnostic settings for public IP address DDoS and flow logs

**Severity:** Recommended  
**Rationale:** Monitor DDoS mitigation events and traffic patterns for security analysis  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/publicIPAddresses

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
