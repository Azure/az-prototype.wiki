# Caching
Governance policies for Caching

**Domain:** `performance`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Layered caching strategy</td><td>L1 in-memory cache (per-instance, <1ms) → L2 Redis cache (distributed, 1-5ms) → L3 CDN/Front Door (edge, <10ms) → Origin database</td></tr>
<tr><td>Cache key design</td><td>Use hierarchical cache keys: {service}:{entity}:{id}:{version} — enables selective invalidation by prefix</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not cache everything — only cache data that is read frequently and changes infrequently</td><td>Apply cache-aside pattern selectively; monitor cache hit ratio to validate effectiveness</td></tr>
<tr><td>Do not use a single global TTL for all cache entries</td><td>Set TTL based on data freshness requirements: 30 days for static assets, 5-15 minutes for API data, 30 minutes for sessions</td></tr>
<tr><td>Do not cache without monitoring cache hit ratio</td><td>Track cache hit/miss ratio via Redis INFO command or Application Insights custom metrics; target >80% hit ratio</td></tr>
<tr><td>Do not serve stale data without a revalidation strategy</td><td>Use stale-while-revalidate pattern: serve stale data while fetching fresh data in background</td></tr>
</tbody>
</table>

### References

- [Azure Cache for Redis best practices](https://learn.microsoft.com/azure/azure-cache-for-redis/cache-best-practices-development)
- [Front Door caching](https://learn.microsoft.com/azure/frontdoor/front-door-caching)
- [APIM caching policies](https://learn.microsoft.com/azure/api-management/api-management-caching-policies)
- [Cosmos DB integrated cache](https://learn.microsoft.com/azure/cosmos-db/integrated-cache)
- [Cache-aside pattern](https://learn.microsoft.com/azure/architecture/patterns/cache-aside)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-PERF-CACHE-001">WAF-PERF-CACHE-001</a></td><td>Required</td><td>Configure Azure Cache for Redis with managed identity authentication, connection multiplexing, and appropriate eviction policy</td></tr>
<tr><td><a href="#WAF-PERF-CACHE-002">WAF-PERF-CACHE-002</a></td><td>Required</td><td>Configure Front Door or CDN caching with appropriate TTL, cache key customization, and compression</td></tr>
<tr><td><a href="#WAF-PERF-CACHE-003">WAF-PERF-CACHE-003</a></td><td>Recommended</td><td>Implement application-level cache-aside pattern with distributed cache and local memory fallback</td></tr>
<tr><td><a href="#WAF-PERF-CACHE-004">WAF-PERF-CACHE-004</a></td><td>Recommended</td><td>Configure API Management caching policies for frequently accessed API responses</td></tr>
<tr><td><a href="#WAF-PERF-CACHE-005">WAF-PERF-CACHE-005</a></td><td>Recommended</td><td>Enable Cosmos DB integrated cache for read-heavy workloads to reduce RU consumption</td></tr>
</tbody>
</table>

<hr />

## WAF-PERF-CACHE-001
Configure Azure Cache for Redis with managed identity authentication, connection multiplexing, and appropriate eviction policy

**Severity:** Required  
**Rationale:** Redis is the backbone of distributed caching; misconfigured connections cause connection exhaustion and managed identity eliminates key rotation burden  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Cache/redis
- Microsoft.Network/frontDoors
- Microsoft.Cdn/profiles
- Microsoft.ApiManagement/service
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Web/sites
- Microsoft.App/containerApps

<hr />

## WAF-PERF-CACHE-002
Configure Front Door or CDN caching with appropriate TTL, cache key customization, and compression

**Severity:** Required  
**Rationale:** Edge caching reduces origin load by 70-90% for static content and improves latency from seconds to milliseconds  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Cache/redis
- Microsoft.Network/frontDoors
- Microsoft.Cdn/profiles
- Microsoft.ApiManagement/service
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Web/sites
- Microsoft.App/containerApps

<hr />

## WAF-PERF-CACHE-003
Implement application-level cache-aside pattern with distributed cache and local memory fallback

**Severity:** Recommended  
**Rationale:** Cache-aside reduces database load by 80-95% for read-heavy workloads; layered caching (L1 memory + L2 Redis) minimizes network round-trips  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect`

### Targets

- Microsoft.Cache/redis
- Microsoft.Network/frontDoors
- Microsoft.Cdn/profiles
- Microsoft.ApiManagement/service
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Web/sites
- Microsoft.App/containerApps

<hr />

## WAF-PERF-CACHE-004
Configure API Management caching policies for frequently accessed API responses

**Severity:** Recommended  
**Rationale:** APIM built-in cache reduces backend load and latency without application code changes; external Redis cache provides persistence  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Cache/redis
- Microsoft.Network/frontDoors
- Microsoft.Cdn/profiles
- Microsoft.ApiManagement/service
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Web/sites
- Microsoft.App/containerApps

<hr />

## WAF-PERF-CACHE-005
Enable Cosmos DB integrated cache for read-heavy workloads to reduce RU consumption

**Severity:** Recommended  
**Rationale:** Cosmos DB integrated cache provides item and query cache at the gateway level, reducing RU consumption by 50-90% for repeated reads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Cache/redis
- Microsoft.Network/frontDoors
- Microsoft.Cdn/profiles
- Microsoft.ApiManagement/service
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Web/sites
- Microsoft.App/containerApps

<hr />
