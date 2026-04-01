# Performance Policies

**5 services, 25 rules**

---

## Caching

**File**: `caching.policy.yaml`
**Services**: redis-cache, front-door, cdn, api-management, cosmos-db, app-service, container-apps

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| CACHE-001 | required | Configure Azure Cache for Redis with managed identity authentication, connection multiplexing, and appropriate eviction policy |
| CACHE-002 | required | Configure Front Door or CDN caching with appropriate TTL, cache key customization, and compression |
| CACHE-003 | recommended | Implement application-level cache-aside pattern with distributed cache and local memory fallback |
| CACHE-004 | recommended | Configure API Management caching policies for frequently accessed API responses |
| CACHE-005 | recommended | Enable Cosmos DB integrated cache for read-heavy workloads to reduce RU consumption |

**CACHE-001 Prohibitions:**
- NEVER use access keys for Redis authentication — use Entra (aad-enabled: true) with managed identity
- NEVER use allkeys-random or noeviction policy — volatile-lru ensures only TTL-bearing keys are evicted
- NEVER set maxmemory-reserved to 0 — reserve at least 10% of cache size for non-cache operations
- NEVER create one connection per request — use connection multiplexing (StackExchange.Redis ConnectionMultiplexer or equivalent)
- NEVER store cache entries without TTL — all cache entries must have explicit expiration

**CACHE-002 Prohibitions:**
- NEVER cache responses containing Authorization headers or Set-Cookie headers
- NEVER set static asset cache TTL below 1 day — use cache-busting filenames (hash in URL) for versioning
- NEVER cache POST, PUT, DELETE, or PATCH requests
- NEVER use the same cache TTL for static assets and API responses — static assets should be 30+ days, API responses 1-15 minutes
- NEVER skip compression for text-based content types (HTML, CSS, JS, JSON, SVG)

**CACHE-003 Prohibitions:**
- NEVER cache without TTL — all cached entries must expire
- NEVER use unbounded in-memory cache — set SizeLimit to prevent OOM
- NEVER skip cache invalidation strategy — define how cache entries are invalidated on writes
- NEVER cache sensitive data (PII, credentials, tokens) in shared/distributed cache without encryption
- NEVER use cache as primary data store — cache is volatile and can be evicted at any time

**CACHE-004 Prohibitions:**
- NEVER cache POST/PUT/DELETE/PATCH responses in APIM
- NEVER use APIM internal cache for production — use external Redis cache for persistence and scale
- NEVER set cache-store duration > 3600 seconds (1 hour) for API responses — stale data risks outweigh performance gains
- NEVER omit vary-by-header for Accept and Accept-Encoding — different representations must be cached separately
- NEVER cache responses with Set-Cookie or Authorization headers

**CACHE-005 Prohibitions:**
- NEVER use Cosmos DB integrated cache with Strong consistency — cache requires Eventual or Session
- NEVER use Direct connection mode with dedicated gateway — only Gateway mode routes through the cache
- NEVER provision dedicated gateway for serverless Cosmos DB accounts — it is not supported
- NEVER assume integrated cache handles write-through — it is a read-only cache with automatic invalidation

### Anti-Patterns

- **Don't**: Do not cache everything — only cache data that is read frequently and changes infrequently
  **Instead**: Apply cache-aside pattern selectively; monitor cache hit ratio to validate effectiveness
- **Don't**: Do not use a single global TTL for all cache entries
  **Instead**: Set TTL based on data freshness requirements: 30 days for static assets, 5-15 minutes for API data, 30 minutes for sessions
- **Don't**: Do not cache without monitoring cache hit ratio
  **Instead**: Track cache hit/miss ratio via Redis INFO command or Application Insights custom metrics; target >80% hit ratio
- **Don't**: Do not serve stale data without a revalidation strategy
  **Instead**: Use stale-while-revalidate pattern: serve stale data while fetching fresh data in background

### References

- [Azure Cache for Redis best practices](https://learn.microsoft.com/azure/azure-cache-for-redis/cache-best-practices-development)
- [Front Door caching](https://learn.microsoft.com/azure/frontdoor/front-door-caching)
- [APIM caching policies](https://learn.microsoft.com/azure/api-management/api-management-caching-policies)
- [Cosmos DB integrated cache](https://learn.microsoft.com/azure/cosmos-db/integrated-cache)
- [Cache-aside pattern](https://learn.microsoft.com/azure/architecture/patterns/cache-aside)

---

## Compute Optimization

**File**: `compute-optimization.policy.yaml`
**Services**: container-apps, aks, app-service, functions, virtual-machines

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| COMP-001 | required | Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues |
| COMP-002 | recommended | Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments |
| COMP-003 | required | Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention |
| COMP-004 | required | Configure Azure Functions timeout, concurrency, and batching settings in host.json |
| COMP-005 | required | Offload long-running operations to asynchronous processing with queues and background workers |

**COMP-001 Prohibitions:**
- NEVER deploy containers without explicit CPU and memory resource limits
- NEVER set CPU > 2.0 or memory > 4Gi per container in Container Apps — use dedicated workload profiles for larger workloads
- NEVER omit health probes (liveness, readiness, startup) — they are essential for reliable scaling and self-healing
- NEVER set liveness probe initialDelaySeconds < 5 — give the application time to start
- NEVER skip the startup probe for slow-starting applications — liveness probes will kill containers during startup

**COMP-002 Prohibitions:**
- NEVER deploy directly to the production slot — always deploy to staging and swap
- NEVER use slots on Basic (B1) tier — slots require Standard (S1) or higher
- NEVER omit slot-sticky settings for environment-specific configuration (connection strings, feature flags)
- NEVER forget to warm up the staging slot before swapping — cold swaps cause latency spikes

**COMP-003 Prohibitions:**
- NEVER deploy Kubernetes pods without resource requests — the scheduler cannot make optimal placement decisions
- NEVER deploy pods without resource limits — a single pod can consume all node resources
- NEVER set CPU limits equal to requests for bursty workloads — allow 1.5-2x headroom
- NEVER set memory limits lower than requests — this is invalid and will be rejected
- NEVER omit health probes (liveness, readiness, startup) on AKS pods
- NEVER skip LimitRange on namespaces — it provides defaults for pods that omit resource specs

**COMP-004 Prohibitions:**
- NEVER set functionTimeout > 10 minutes on Consumption plan — it will be rejected
- NEVER set maxConcurrentRequests > 500 — this can exhaust downstream resources
- NEVER set maxDequeueCount > 10 — poison messages should fail fast and move to dead-letter queue
- NEVER disable dynamicThrottlesEnabled — it prevents resource exhaustion under load
- NEVER omit Application Insights sampling — unsampled telemetry can cost more than the function itself
- NEVER use in-process .NET model for new functions — use isolated worker model (.NET 8+)

**COMP-005 Prohibitions:**
- NEVER process operations > 5 seconds synchronously in HTTP request handlers
- NEVER use HTTP polling without a status endpoint — always provide a status URL in the 202 response
- NEVER use Storage Queues for mission-critical workloads — use Service Bus for guaranteed delivery, dead-lettering, and ordering
- NEVER set lockDuration < 1 minute for processing queues — short locks cause duplicate processing
- NEVER skip dead-letter queue monitoring — failed messages accumulate silently
- NEVER disable duplicate detection for idempotency-sensitive workloads

### Anti-Patterns

- **Don't**: Do not run long-running operations in HTTP request handlers
  **Instead**: Enqueue to Service Bus and process asynchronously; return 202 Accepted with a status URL
- **Don't**: Do not deploy containers or pods without resource limits
  **Instead**: Define explicit CPU and memory requests/limits based on workload profiling
- **Don't**: Do not deploy directly to production App Service slot
  **Instead**: Deploy to staging slot, warm up, then swap to production for zero-downtime deployment
- **Don't**: Do not use default Azure Functions host.json settings
  **Instead**: Configure timeout, concurrency, batching, and sampling based on workload requirements

### References

- [Container Apps resource management](https://learn.microsoft.com/azure/container-apps/containers)
- [AKS resource management](https://learn.microsoft.com/azure/aks/developer-best-practices-resource-management)
- [App Service deployment slots](https://learn.microsoft.com/azure/app-service/deploy-staging-slots)
- [Azure Functions host.json reference](https://learn.microsoft.com/azure/azure-functions/functions-host-json)
- [Async request-reply pattern](https://learn.microsoft.com/azure/architecture/patterns/async-request-reply)

---

## Database Optimization

**File**: `database-optimization.policy.yaml`
**Services**: sql-database, cosmos-db, postgresql-flexible, redis-cache

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| DBPERF-001 | required | Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns |
| DBPERF-002 | required | Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns |
| DBPERF-003 | required | Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL |
| DBPERF-004 | recommended | Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary |
| DBPERF-005 | required | Enable Query Performance Insight and diagnostic settings for database performance monitoring |

**DBPERF-001 Prohibitions:**
- NEVER deploy a SQL database without defining indexes for primary query patterns in deploy.sh
- NEVER create indexes on every column — over-indexing degrades write performance
- NEVER use clustered indexes on frequently updated columns — use nonclustered instead
- NEVER skip INCLUDE columns in nonclustered indexes — covering indexes eliminate key lookups
- NEVER create indexes without IF NOT EXISTS guards — re-running deploy.sh must be idempotent

**DBPERF-002 Prohibitions:**
- NEVER use low-cardinality fields as partition keys — /status, /type, /category will create hot partitions
- NEVER use time-based fields as the sole partition key — /createdDate creates a hot partition for recent data
- NEVER design queries that require cross-partition fan-out for common read operations
- NEVER set partitionKey.version to 1 — always use version 2 for larger key support
- NEVER index large text or binary fields — exclude them from indexing policy
- NEVER omit composite indexes for ORDER BY queries on multiple fields

**DBPERF-003 Prohibitions:**
- NEVER create a new database connection per request — always use connection pooling
- NEVER set Max Pool Size > 200 — excessive connections exhaust database resources
- NEVER set Min Pool Size = 0 for production — cold connections add latency to first requests
- NEVER omit Connection Timeout — default timeouts (15-30s) can cause thread starvation
- NEVER use connection strings with passwords — use managed identity (Authentication=Active Directory Default)
- NEVER use Cosmos DB Gateway mode in production for latency-sensitive workloads — use Direct mode

**DBPERF-004 Prohibitions:**
- NEVER route write operations to read replicas — they are read-only
- NEVER assume read replicas are synchronous — there is replication lag (typically 1-5 seconds)
- NEVER use read replicas for dev/POC — they double database cost
- NEVER deploy read replicas in the same availability zone as the primary — use cross-zone for HA
- NEVER use ApplicationIntent=ReadOnly for operations requiring strong consistency

**DBPERF-005 Prohibitions:**
- NEVER deploy databases without diagnostic settings to Log Analytics
- NEVER disable Query Store — it is essential for identifying slow queries
- NEVER skip Deadlocks and Timeouts log categories — they indicate critical performance issues
- NEVER disable Automatic Tuning for Azure SQL — it provides automated index and plan recommendations

### Anti-Patterns

- **Don't**: Do not use SELECT * in application queries
  **Instead**: Select only required columns and use covering indexes with INCLUDE
- **Don't**: Do not use cross-partition queries in Cosmos DB for common operations
  **Instead**: Design partition keys to align with primary query patterns; use point reads where possible
- **Don't**: Do not create database connections in a loop
  **Instead**: Use connection pooling with Min/Max Pool Size configured in the connection string
- **Don't**: Do not skip indexing for known query patterns
  **Instead**: Create nonclustered indexes with INCLUDE columns for all primary query patterns in deploy.sh

### References

- [SQL Database performance monitoring](https://learn.microsoft.com/azure/azure-sql/database/monitor-tune-overview)
- [Cosmos DB partition key design](https://learn.microsoft.com/azure/cosmos-db/partitioning-overview)
- [PostgreSQL performance tuning](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-query-performance-insight)
- [SQL indexing best practices](https://learn.microsoft.com/sql/relational-databases/indexes/indexes)
- [Azure SQL read scale-out](https://learn.microsoft.com/azure/azure-sql/database/read-scale-out)

---

## Monitoring Observability

**File**: `monitoring-observability.policy.yaml`
**Services**: app-insights, log-analytics, app-service, container-apps, functions, aks, api-management

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| OBS-001 | required | Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key |
| OBS-002 | required | Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization |
| OBS-003 | required | Enable W3C distributed tracing with trace context propagation across all services in the request chain |
| OBS-004 | recommended | Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls |
| OBS-005 | recommended | Configure availability tests for public endpoints — standard URL ping test and multi-step web tests |

**OBS-001 Prohibitions:**
- NEVER deploy application compute without Application Insights — it is the primary observability tool
- NEVER use InstrumentationKey — always use ConnectionString (InstrumentationKey is deprecated)
- NEVER set sampling rate below 10% in production — too much data loss for meaningful analysis
- NEVER set sampling rate to 100% in production with high traffic — costs will be excessive
- NEVER store Application Insights connection string as a public-facing environment variable — use secrets or Key Vault references
- NEVER use Classic Application Insights (standalone) — always use workspace-based (LogAnalytics ingestion)

**OBS-002 Prohibitions:**
- NEVER deploy without at minimum latency, error rate, and CPU utilization alerts
- NEVER set alert evaluation frequency > 15 minutes — slow detection delays incident response
- NEVER create alerts without an action group — silent alerts are useless
- NEVER use only Sev3/Sev4 for error rate alerts — failed requests should be Sev1 or Sev2
- NEVER set CPU alert threshold below 70% — normal load can trigger false alarms

**OBS-003 Prohibitions:**
- NEVER use separate Application Insights resources for services that communicate — correlation requires shared resource or shared workspace
- NEVER disable W3C trace context propagation — it is the standard for distributed tracing
- NEVER use AI-only correlation mode — always use W3C (or AI_AND_W3C for backward compatibility)
- NEVER omit custom span attributes for business-relevant fields (order ID, tenant ID, user ID)

**OBS-004 Prohibitions:**
- NEVER deploy without saved KQL queries for P95 latency, error rate, and throughput
- NEVER query across multiple time ranges in a single KQL query — use parameterized time ranges
- NEVER use count() without time bins — unbinned counts hide temporal patterns

**OBS-005 Prohibitions:**
- NEVER deploy public-facing endpoints without availability tests
- NEVER test from fewer than 3 geographic locations — insufficient for reliable failure detection
- NEVER set availability test frequency > 10 minutes — slow detection delays incident response
- NEVER skip the availability alert — tests without alerts only provide historical data
- NEVER test internal/private endpoints with availability tests — they run from Azure global POPs
- NEVER use availability tests as the sole health check — they complement, not replace, internal health probes

### Anti-Patterns

- **Don't**: Do not deploy applications without Application Insights
  **Instead**: Enable auto-instrumentation via APPLICATIONINSIGHTS_CONNECTION_STRING on all compute resources
- **Don't**: Do not use InstrumentationKey for Application Insights configuration
  **Instead**: Use ConnectionString — InstrumentationKey is deprecated and does not support regional ingestion
- **Don't**: Do not create alerts without action groups
  **Instead**: Configure action groups with email, webhook, or Logic App receivers for all metric alerts
- **Don't**: Do not rely solely on internal health probes
  **Instead**: Add external availability tests from multiple global locations to detect network-level outages

### References

- [Application Insights overview](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [KQL query language reference](https://learn.microsoft.com/azure/data-explorer/kusto/query/)
- [Metric alerts](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-metric-overview)
- [Distributed tracing](https://learn.microsoft.com/azure/azure-monitor/app/distributed-trace-data)
- [Availability tests](https://learn.microsoft.com/azure/azure-monitor/app/availability-overview)

---

## Networking Optimization

**File**: `networking-optimization.policy.yaml`
**Services**: front-door, cdn, app-service, api-management, traffic-manager, virtual-machines, load-balancer, virtual-network, vpn-gateway, expressroute

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| NETPERF-001 | required | Serve static content through CDN or Front Door — configure origin groups, caching, and compression for optimal delivery |
| NETPERF-002 | recommended | Configure connection keep-alive and HTTP/2 for App Service and API Management to reduce connection overhead |
| NETPERF-003 | recommended | Configure multi-region deployment with Traffic Manager or Front Door for latency-sensitive production workloads |
| NETPERF-004 | recommended | Enable accelerated networking for production VMs and VMSS to reduce latency and increase throughput |
| NETPERF-005 | recommended | Select ExpressRoute over VPN Gateway for production workloads requiring predictable latency, high throughput, or private network connectivity |

**NETPERF-001 Prohibitions:**
- NEVER serve static content directly from App Service or Container Apps — always use CDN/Front Door
- NEVER disable compression for text-based content types — it reduces transfer size by 60-80%
- NEVER use IgnoreQueryString for API routes — query parameters affect response content
- NEVER set health probe interval > 60 seconds for production origins — slow detection delays failover
- NEVER expose App Service directly to the internet when using Front Door — restrict access via Front Door ID header

**NETPERF-002 Prohibitions:**
- NEVER disable HTTP/2 unless specifically required for compatibility — it provides significant performance improvements
- NEVER disable alwaysOn on Standard or higher plans — cold starts add 5-30 seconds to first request
- NEVER set backend timeout > 120 seconds in APIM — long timeouts cause cascading failures
- NEVER enable WebSockets unless the application requires bidirectional communication — it consumes persistent connections

**NETPERF-003 Prohibitions:**
- NEVER deploy production latency-sensitive applications in a single region without explicit justification
- NEVER set DNS TTL > 300 seconds for multi-region deployments — slow DNS failover causes extended outages
- NEVER use Weighted routing for latency optimization — use Performance routing
- NEVER deploy multi-region without data replication strategy — compute failover without data failover is incomplete
- NEVER skip health probes on Traffic Manager endpoints — unhealthy origins must be removed from rotation

**NETPERF-004 Prohibitions:**
- NEVER deploy production VMs without accelerated networking on supported VM sizes
- NEVER enable accelerated networking on B-series (burstable) VMs — they do not support it
- NEVER enable accelerated networking on VMs with fewer than 2 vCPUs — minimum 2 vCPU required

**NETPERF-005 Prohibitions:**
- NEVER use VPN Gateway for production workloads requiring < 10ms latency to Azure — use ExpressRoute
- NEVER use ExpressRoute for dev/POC — VPN Gateway is sufficient and significantly cheaper
- NEVER deploy ExpressRoute without redundant circuits — single circuit is a single point of failure
- NEVER use Basic VPN Gateway SKU for production — it lacks active-active and zone-redundancy

### Anti-Patterns

- **Don't**: Do not serve static content from application servers
  **Instead**: Host static content in Storage Account and serve through Front Door/CDN with edge caching
- **Don't**: Do not deploy production applications in a single region
  **Instead**: Use multi-region deployment with Traffic Manager or Front Door for latency and availability
- **Don't**: Do not use VPN Gateway for latency-sensitive production workloads
  **Instead**: Use ExpressRoute for predictable, low-latency private connectivity
- **Don't**: Do not skip accelerated networking for production VMs
  **Instead**: Enable enableAcceleratedNetworking on all D/E/F/M-series VM NICs

### References

- [Azure Front Door routing](https://learn.microsoft.com/azure/frontdoor/front-door-routing-architecture)
- [Traffic Manager routing methods](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-routing-methods)
- [Accelerated Networking](https://learn.microsoft.com/azure/virtual-network/accelerated-networking-overview)
- [ExpressRoute overview](https://learn.microsoft.com/azure/expressroute/expressroute-introduction)
- [Multi-region web application](https://learn.microsoft.com/azure/architecture/reference-architectures/app-service-web-app/multi-region)

---
