# Redis Cache
Governance policies for Redis Cache

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Premium Redis with private endpoint and Entra auth</td><td>Zone-redundant Premium Redis with TLS 1.2, private endpoint, and Entra authentication</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use Basic or Standard SKU for production workloads</td><td>Use Premium or Enterprise SKU for clustering, persistence, and VNet support</td></tr>
<tr><td>Do not enable the non-SSL port</td><td>Set enableNonSslPort: false and enforce TLS 1.2</td></tr>
</tbody>
</table>

### References

- [Azure Cache for Redis documentation](https://learn.microsoft.com/azure/azure-cache-for-redis/cache-overview)
- [Redis security best practices](https://learn.microsoft.com/azure/azure-cache-for-redis/cache-best-practices-security)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-RED-001">AZ-RED-001</a></td><td>Required</td><td>Deploy Azure Cache for Redis with Premium or Enterprise SKU, TLS 1.2, and public access disabled</td></tr>
<tr><td><a href="#AZ-RED-002">AZ-RED-002</a></td><td>Required</td><td>Disable the non-SSL port and enforce TLS 1.2 for all connections</td></tr>
<tr><td><a href="#AZ-RED-003">AZ-RED-003</a></td><td>Recommended</td><td>Use Microsoft Entra authentication instead of access keys</td></tr>
<tr><td><a href="#AZ-RED-004">AZ-RED-004</a></td><td>Recommended</td><td>Enable diagnostic settings for Redis cache metrics and connection logs</td></tr>
</tbody>
</table>

<hr />

## AZ-RED-001
Deploy Azure Cache for Redis with Premium or Enterprise SKU, TLS 1.2, and public access disabled

**Severity:** Required  
**Rationale:** Premium/Enterprise SKUs support VNet injection, clustering, and data persistence; TLS 1.2 secures in-transit data  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cache/redis

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-redis</td><td>Private endpoint for Redis Cache with groupId 'redisCache'</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.redis.cache.windows.net</td><td>Private DNS zone for Redis Cache private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-redis</td><td>Diagnostic settings routing Redis metrics and connection logs to Log Analytics</td></tr>
<tr><td>Microsoft.Cache/redis/accessPolicyAssignments</td><td>worker-data-access</td><td>Data-plane access policy assignment for managed identity (NOT standard RBAC)</td></tr>
</tbody>
</table>

<hr />

## AZ-RED-002
Disable the non-SSL port and enforce TLS 1.2 for all connections

**Severity:** Required  
**Rationale:** Port 6379 sends data in plaintext; all Redis traffic must be encrypted in transit  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Cache/redis

<hr />

## AZ-RED-003
Use Microsoft Entra authentication instead of access keys

**Severity:** Recommended  
**Rationale:** Entra auth eliminates shared key management and supports fine-grained RBAC  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Cache/redis

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Cache/redis/accessPolicyAssignments</td><td>app-data-access</td><td>Data Owner or Data Contributor access policy for managed identity (NOT standard RBAC)</td></tr>
</tbody>
</table>

<hr />

## AZ-RED-004
Enable diagnostic settings for Redis cache metrics and connection logs

**Severity:** Recommended  
**Rationale:** Monitor cache hit ratio, connected clients, memory usage, and server load  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Cache/redis

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Redis Cache diagnostic data</td></tr>
</tbody>
</table>

<hr />
