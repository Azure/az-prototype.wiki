# Traffic Manager
Governance policies for Traffic Manager

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Traffic Manager with Performance routing and HTTPS monitoring</td><td>Multi-region failover with Performance routing and health probes</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use HTTP health monitoring for production endpoints</td><td>Always use HTTPS monitoring with a proper health check path</td></tr>
<tr><td>Do not use Traffic Manager with a single endpoint</td><td>Use at least two endpoints in different regions for high availability</td></tr>
</tbody>
</table>

### References

- [Traffic Manager documentation](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-overview)
- [Traffic Manager routing methods](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-routing-methods)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-TM-001">AZ-TM-001</a></td><td>Required</td><td>Configure Traffic Manager profile with appropriate routing method and HTTPS monitoring</td></tr>
<tr><td><a href="#AZ-TM-002">AZ-TM-002</a></td><td>Required</td><td>Configure endpoints with proper priority and geographic constraints</td></tr>
<tr><td><a href="#AZ-TM-003">AZ-TM-003</a></td><td>Recommended</td><td>Enable diagnostic settings for Traffic Manager profile</td></tr>
<tr><td><a href="#AZ-TM-004">AZ-TM-004</a></td><td>Recommended</td><td>Use nested profiles for complex routing topologies</td></tr>
</tbody>
</table>

<hr />

## AZ-TM-001
Configure Traffic Manager profile with appropriate routing method and HTTPS monitoring

**Severity:** Required  
**Rationale:** HTTPS monitoring ensures endpoints are reachable and TLS is functional; routing method must match traffic pattern  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/trafficManagerProfiles

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/trafficManagerProfiles/azureEndpoints</td><td>ep-azure</td><td>Azure endpoint definitions</td></tr>
<tr><td>Microsoft.Network/trafficManagerProfiles/externalEndpoints</td><td>ep-external</td><td>External endpoint definitions</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-udr</td><td>Route logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-TM-002
Configure endpoints with proper priority and geographic constraints

**Severity:** Required  
**Rationale:** Endpoint configuration determines traffic distribution and failover behavior  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/trafficManagerProfiles

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/trafficManagerProfiles</td><td>tm-profile</td><td>Parent profile</td></tr>
<tr><td>Microsoft.Web/sites</td><td>app</td><td>Target resources</td></tr>
</tbody>
</table>

<hr />

## AZ-TM-003
Enable diagnostic settings for Traffic Manager profile

**Severity:** Recommended  
**Rationale:** Monitor endpoint health probe results and DNS query patterns  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/trafficManagerProfiles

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

## AZ-TM-004
Use nested profiles for complex routing topologies

**Severity:** Recommended  
**Rationale:** Nested profiles allow combining routing methods (e.g., Performance at top, Weighted at region level)  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/trafficManagerProfiles

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/trafficManagerProfiles</td><td>tm-child</td><td>Child profile</td></tr>
</tbody>
</table>

<hr />
