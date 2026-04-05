# Load Balancer
Governance policies for Load Balancer

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Internal Standard Load Balancer with health probes</td><td>Standard internal LB with TCP health probes and explicit outbound rules</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use Basic Load Balancer for new deployments</td><td>Always use Standard SKU — Basic is being retired</td></tr>
<tr><td>Do not rely on implicit SNAT for production outbound connectivity</td><td>Use explicit outbound rules or NAT Gateway for deterministic SNAT</td></tr>
</tbody>
</table>

### References

- [Azure Load Balancer documentation](https://learn.microsoft.com/azure/load-balancer/load-balancer-overview)
- [Standard Load Balancer and outbound connections](https://learn.microsoft.com/azure/load-balancer/load-balancer-outbound-connections)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-LB-001">AZ-LB-001</a></td><td>Required</td><td>Deploy Load Balancer with Standard SKU — Basic SKU is being retired</td></tr>
<tr><td><a href="#AZ-LB-002">AZ-LB-002</a></td><td>Required</td><td>Enable TCP reset on idle timeout for all load balancing rules</td></tr>
<tr><td><a href="#AZ-LB-003">AZ-LB-003</a></td><td>Recommended</td><td>Use explicit outbound rules instead of implicit SNAT for outbound connectivity</td></tr>
<tr><td><a href="#AZ-LB-004">AZ-LB-004</a></td><td>Recommended</td><td>Enable diagnostic settings for Load Balancer health probe and SNAT metrics</td></tr>
</tbody>
</table>

<hr />

## AZ-LB-001
Deploy Load Balancer with Standard SKU — Basic SKU is being retired

**Severity:** Required  
**Rationale:** Basic LB lacks zone redundancy, SLA, backend pool flexibility, and will be retired September 2025  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/loadBalancers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/publicIPAddresses</td><td>pip-lb</td><td>Standard SKU static for public LB, omit for internal LB</td></tr>
<tr><td>Microsoft.Network/networkSecurityGroups</td><td>nsg-resource</td><td>Required for Standard LB backends — no default allow</td></tr>
<tr><td>Microsoft.Network/loadBalancers/outboundRules</td><td>outbound-rule</td><td>Explicit outbound if disableOutboundSnat is true</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-metrics</td><td>Route metrics to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-LB-002
Enable TCP reset on idle timeout for all load balancing rules

**Severity:** Required  
**Rationale:** TCP reset on idle prevents half-open connections that cause application errors  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/loadBalancers

<hr />

## AZ-LB-003
Use explicit outbound rules instead of implicit SNAT for outbound connectivity

**Severity:** Recommended  
**Rationale:** Implicit SNAT has port exhaustion risks; explicit outbound rules give control over SNAT ports  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/loadBalancers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/publicIPAddresses</td><td>pip-outbound</td><td>Dedicated outbound public IP</td></tr>
<tr><td>Microsoft.Network/natGateways</td><td>nat-gw</td><td>Alternative — use NAT Gateway instead of outbound rules</td></tr>
</tbody>
</table>

<hr />

## AZ-LB-004
Enable diagnostic settings for Load Balancer health probe and SNAT metrics

**Severity:** Recommended  
**Rationale:** Monitor backend health, SNAT port utilization, and data path availability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/loadBalancers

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
