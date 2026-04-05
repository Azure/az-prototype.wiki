# Redis Cache
Governance policies for Redis Cache

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Premium Redis with private endpoint and Entra auth | Zone-redundant Premium Redis with TLS 1.2, private endpoint, and Entra authentication |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use Basic or Standard SKU for production workloads | Use Premium or Enterprise SKU for clustering, persistence, and VNet support |
| Do not enable the non-SSL port | Set enableNonSslPort: false and enforce TLS 1.2 |

### References

- [Azure Cache for Redis documentation](https://learn.microsoft.com/azure/azure-cache-for-redis/cache-overview)
- [Redis security best practices](https://learn.microsoft.com/azure/azure-cache-for-redis/cache-best-practices-security)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-RED-001](#AZ-RED-001)</span> | Required | Deploy Azure Cache for Redis with Premium or Enterprise SKU, TLS 1.2, and public access disabled |
| <span style="text-wrap:nowrap;">[AZ-RED-002](#AZ-RED-002)</span> | Required | Disable the non-SSL port and enforce TLS 1.2 for all connections |
| <span style="text-wrap:nowrap;">[AZ-RED-003](#AZ-RED-003)</span> | Recommended | Use Microsoft Entra authentication instead of access keys |
| <span style="text-wrap:nowrap;">[AZ-RED-004](#AZ-RED-004)</span> | Recommended | Enable diagnostic settings for Redis cache metrics and connection logs |

<hr />

## AZ-RED-001
Deploy Azure Cache for Redis with Premium or Enterprise SKU, TLS 1.2, and public access disabled

**Severity:** Required  
**Rationale:** Premium/Enterprise SKUs support VNet injection, clustering, and data persistence; TLS 1.2 secures in-transit data  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cache/redis

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-redis</span> | Private endpoint for Redis Cache with groupId 'redisCache' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.redis.cache.windows.net</span> | Private DNS zone for Redis Cache private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-redis</span> | Diagnostic settings routing Redis metrics and connection logs to Log Analytics |
| <span style="text-wrap:nowrap;">Microsoft.Cache/redis/accessPolicyAssignments</span> | <span style="text-wrap:nowrap;">worker-data-access</span> | Data-plane access policy assignment for managed identity (NOT standard RBAC) |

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

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cache/redis/accessPolicyAssignments</span> | <span style="text-wrap:nowrap;">app-data-access</span> | Data Owner or Data Contributor access policy for managed identity (NOT standard RBAC) |

<hr />

## AZ-RED-004
Enable diagnostic settings for Redis cache metrics and connection logs

**Severity:** Recommended  
**Rationale:** Monitor cache hit ratio, connected clients, memory usage, and server load  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Cache/redis

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Redis Cache diagnostic data |

<hr />
