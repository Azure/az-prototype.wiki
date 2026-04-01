# Performance Policies

**5 services, 25 rules**

---

## Caching

**File**: `caching.policy.yaml`
**Services**: redis-cache, front-door, cdn, api-management, cosmos-db, app-service, container-apps

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| WAF-PERF-CACHE-001 | **[required]** Configure Azure Cache for Redis with managed identity authentication, connection multiplexing, and appropriate eviction policy<br /><br />NEVER: NEVER use access keys for Redis authentication — use Entra (aad-enabled: true) with managed identity<br />NEVER: NEVER use allkeys-random or noeviction policy — volatile-lru ensures only TTL-bearing keys are evicted<br />NEVER: NEVER set maxmemory-reserved to 0 — reserve at least 10% of cache size for non-cache operations<br />NEVER: NEVER create one connection per request — use connection multiplexing (StackExchange.Redis ConnectionMultiplexer or equivalent)<br />NEVER: NEVER store cache entries without TTL — all cache entries must have explicit expiration | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-PERF-CACHE-002 | **[required]** Configure Front Door or CDN caching with appropriate TTL, cache key customization, and compression<br /><br />NEVER: NEVER cache responses containing Authorization headers or Set-Cookie headers<br />NEVER: NEVER set static asset cache TTL below 1 day — use cache-busting filenames (hash in URL) for versioning<br />NEVER: NEVER cache POST, PUT, DELETE, or PATCH requests<br />NEVER: NEVER use the same cache TTL for static assets and API responses — static assets should be 30+ days, API responses 1-15 minutes<br />NEVER: NEVER skip compression for text-based content types (HTML, CSS, JS, JSON, SVG) | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-PERF-CACHE-003 | **[recommended]** Implement application-level cache-aside pattern with distributed cache and local memory fallback<br /><br />NEVER: NEVER cache without TTL — all cached entries must expire<br />NEVER: NEVER use unbounded in-memory cache — set SizeLimit to prevent OOM<br />NEVER: NEVER skip cache invalidation strategy — define how cache entries are invalidated on writes<br />NEVER: NEVER cache sensitive data (PII, credentials, tokens) in shared/distributed cache without encryption<br />NEVER: NEVER use cache as primary data store — cache is volatile and can be evicted at any time | `app-developer`, `cloud-architect` |
| WAF-PERF-CACHE-004 | **[recommended]** Configure API Management caching policies for frequently accessed API responses<br /><br />NEVER: NEVER cache POST/PUT/DELETE/PATCH responses in APIM<br />NEVER: NEVER use APIM internal cache for production — use external Redis cache for persistence and scale<br />NEVER: NEVER set cache-store duration > 3600 seconds (1 hour) for API responses — stale data risks outweigh performance gains<br />NEVER: NEVER omit vary-by-header for Accept and Accept-Encoding — different representations must be cached separately<br />NEVER: NEVER cache responses with Set-Cookie or Authorization headers | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-PERF-CACHE-005 | **[recommended]** Enable Cosmos DB integrated cache for read-heavy workloads to reduce RU consumption<br /><br />NEVER: NEVER use Cosmos DB integrated cache with Strong consistency — cache requires Eventual or Session<br />NEVER: NEVER use Direct connection mode with dedicated gateway — only Gateway mode routes through the cache<br />NEVER: NEVER provision dedicated gateway for serverless Cosmos DB accounts — it is not supported<br />NEVER: NEVER assume integrated cache handles write-through — it is a read-only cache with automatic invalidation | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |

### Anti-Patterns

- **Don't**: Do not cache everything — only cache data that is read frequently and changes infrequently
  **Instead**: Apply cache-aside pattern selectively; monitor cache hit ratio to validate effectiveness
- **Don't**: Do not use a single global TTL for all cache entries
  **Instead**: Set TTL based on data freshness requirements: 30 days for static assets, 5-15 minutes for API data, 30 minutes for sessions
- **Don't**: Do not cache without monitoring cache hit ratio
  **Instead**: Track cache hit/miss ratio via Redis INFO command or Application Insights custom metrics; target >80% hit ratio
- **Don't**: Do not serve stale data without a revalidation strategy
  **Instead**: Use stale-while-revalidate pattern: serve stale data while fetching fresh data in background

<details><summary>References</summary>

- [Azure Cache for Redis best practices](https://learn.microsoft.com/azure/azure-cache-for-redis/cache-best-practices-development)
- [Front Door caching](https://learn.microsoft.com/azure/frontdoor/front-door-caching)
- [APIM caching policies](https://learn.microsoft.com/azure/api-management/api-management-caching-policies)
- [Cosmos DB integrated cache](https://learn.microsoft.com/azure/cosmos-db/integrated-cache)
- [Cache-aside pattern](https://learn.microsoft.com/azure/architecture/patterns/cache-aside)

</details>

---

## Compute Optimization

**File**: `compute-optimization.policy.yaml`
**Services**: container-apps, aks, app-service, functions, virtual-machines

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| WAF-PERF-COMP-001 | **[required]** Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues<br /><br />NEVER: NEVER deploy containers without explicit CPU and memory resource limits<br />NEVER: NEVER set CPU > 2.0 or memory > 4Gi per container in Container Apps — use dedicated workload profiles for larger workloads<br />NEVER: NEVER omit health probes (liveness, readiness, startup) — they are essential for reliable scaling and self-healing<br />NEVER: NEVER set liveness probe initialDelaySeconds < 5 — give the application time to start<br />NEVER: NEVER skip the startup probe for slow-starting applications — liveness probes will kill containers during startup | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-PERF-COMP-002 | **[recommended]** Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments<br /><br />NEVER: NEVER deploy directly to the production slot — always deploy to staging and swap<br />NEVER: NEVER use slots on Basic (B1) tier — slots require Standard (S1) or higher<br />NEVER: NEVER omit slot-sticky settings for environment-specific configuration (connection strings, feature flags)<br />NEVER: NEVER forget to warm up the staging slot before swapping — cold swaps cause latency spikes | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-PERF-COMP-003 | **[required]** Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention<br /><br />NEVER: NEVER deploy Kubernetes pods without resource requests — the scheduler cannot make optimal placement decisions<br />NEVER: NEVER deploy pods without resource limits — a single pod can consume all node resources<br />NEVER: NEVER set CPU limits equal to requests for bursty workloads — allow 1.5-2x headroom<br />NEVER: NEVER set memory limits lower than requests — this is invalid and will be rejected<br />NEVER: NEVER omit health probes (liveness, readiness, startup) on AKS pods<br />NEVER: NEVER skip LimitRange on namespaces — it provides defaults for pods that omit resource specs | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-PERF-COMP-004 | **[required]** Configure Azure Functions timeout, concurrency, and batching settings in host.json<br /><br />NEVER: NEVER set functionTimeout > 10 minutes on Consumption plan — it will be rejected<br />NEVER: NEVER set maxConcurrentRequests > 500 — this can exhaust downstream resources<br />NEVER: NEVER set maxDequeueCount > 10 — poison messages should fail fast and move to dead-letter queue<br />NEVER: NEVER disable dynamicThrottlesEnabled — it prevents resource exhaustion under load<br />NEVER: NEVER omit Application Insights sampling — unsampled telemetry can cost more than the function itself<br />NEVER: NEVER use in-process .NET model for new functions — use isolated worker model (.NET 8+) | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-PERF-COMP-005 | **[required]** Offload long-running operations to asynchronous processing with queues and background workers<br /><br />NEVER: NEVER process operations > 5 seconds synchronously in HTTP request handlers<br />NEVER: NEVER use HTTP polling without a status endpoint — always provide a status URL in the 202 response<br />NEVER: NEVER use Storage Queues for mission-critical workloads — use Service Bus for guaranteed delivery, dead-lettering, and ordering<br />NEVER: NEVER set lockDuration < 1 minute for processing queues — short locks cause duplicate processing<br />NEVER: NEVER skip dead-letter queue monitoring — failed messages accumulate silently<br />NEVER: NEVER disable duplicate detection for idempotency-sensitive workloads | `cloud-architect`, `app-developer`, `terraform-agent`, `bicep-agent` |

### Anti-Patterns

- **Don't**: Do not run long-running operations in HTTP request handlers
  **Instead**: Enqueue to Service Bus and process asynchronously; return 202 Accepted with a status URL
- **Don't**: Do not deploy containers or pods without resource limits
  **Instead**: Define explicit CPU and memory requests/limits based on workload profiling
- **Don't**: Do not deploy directly to production App Service slot
  **Instead**: Deploy to staging slot, warm up, then swap to production for zero-downtime deployment
- **Don't**: Do not use default Azure Functions host.json settings
  **Instead**: Configure timeout, concurrency, batching, and sampling based on workload requirements

<details><summary>References</summary>

- [Container Apps resource management](https://learn.microsoft.com/azure/container-apps/containers)
- [AKS resource management](https://learn.microsoft.com/azure/aks/developer-best-practices-resource-management)
- [App Service deployment slots](https://learn.microsoft.com/azure/app-service/deploy-staging-slots)
- [Azure Functions host.json reference](https://learn.microsoft.com/azure/azure-functions/functions-host-json)
- [Async request-reply pattern](https://learn.microsoft.com/azure/architecture/patterns/async-request-reply)

</details>

---

## Database Optimization

**File**: `database-optimization.policy.yaml`
**Services**: sql-database, cosmos-db, postgresql-flexible, redis-cache

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| WAF-PERF-DB-001 | **[required]** Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns<br /><br />NEVER: NEVER deploy a SQL database without defining indexes for primary query patterns in deploy.sh<br />NEVER: NEVER create indexes on every column — over-indexing degrades write performance<br />NEVER: NEVER use clustered indexes on frequently updated columns — use nonclustered instead<br />NEVER: NEVER skip INCLUDE columns in nonclustered indexes — covering indexes eliminate key lookups<br />NEVER: NEVER create indexes without IF NOT EXISTS guards — re-running deploy.sh must be idempotent | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-PERF-DB-002 | **[required]** Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns<br /><br />NEVER: NEVER use low-cardinality fields as partition keys — /status, /type, /category will create hot partitions<br />NEVER: NEVER use time-based fields as the sole partition key — /createdDate creates a hot partition for recent data<br />NEVER: NEVER design queries that require cross-partition fan-out for common read operations<br />NEVER: NEVER set partitionKey.version to 1 — always use version 2 for larger key support<br />NEVER: NEVER index large text or binary fields — exclude them from indexing policy<br />NEVER: NEVER omit composite indexes for ORDER BY queries on multiple fields | `cloud-architect`, `app-developer`, `terraform-agent`, `bicep-agent` |
| WAF-PERF-DB-003 | **[required]** Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL<br /><br />NEVER: NEVER create a new database connection per request — always use connection pooling<br />NEVER: NEVER set Max Pool Size > 200 — excessive connections exhaust database resources<br />NEVER: NEVER set Min Pool Size = 0 for production — cold connections add latency to first requests<br />NEVER: NEVER omit Connection Timeout — default timeouts (15-30s) can cause thread starvation<br />NEVER: NEVER use connection strings with passwords — use managed identity (Authentication=Active Directory Default)<br />NEVER: NEVER use Cosmos DB Gateway mode in production for latency-sensitive workloads — use Direct mode | `app-developer`, `cloud-architect`, `terraform-agent`, `bicep-agent` |
| WAF-PERF-DB-004 | **[recommended]** Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary<br /><br />NEVER: NEVER route write operations to read replicas — they are read-only<br />NEVER: NEVER assume read replicas are synchronous — there is replication lag (typically 1-5 seconds)<br />NEVER: NEVER use read replicas for dev/POC — they double database cost<br />NEVER: NEVER deploy read replicas in the same availability zone as the primary — use cross-zone for HA<br />NEVER: NEVER use ApplicationIntent=ReadOnly for operations requiring strong consistency | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-PERF-DB-005 | **[required]** Enable Query Performance Insight and diagnostic settings for database performance monitoring<br /><br />NEVER: NEVER deploy databases without diagnostic settings to Log Analytics<br />NEVER: NEVER disable Query Store — it is essential for identifying slow queries<br />NEVER: NEVER skip Deadlocks and Timeouts log categories — they indicate critical performance issues<br />NEVER: NEVER disable Automatic Tuning for Azure SQL — it provides automated index and plan recommendations | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use SELECT * in application queries
  **Instead**: Select only required columns and use covering indexes with INCLUDE
- **Don't**: Do not use cross-partition queries in Cosmos DB for common operations
  **Instead**: Design partition keys to align with primary query patterns; use point reads where possible
- **Don't**: Do not create database connections in a loop
  **Instead**: Use connection pooling with Min/Max Pool Size configured in the connection string
- **Don't**: Do not skip indexing for known query patterns
  **Instead**: Create nonclustered indexes with INCLUDE columns for all primary query patterns in deploy.sh

<details><summary>References</summary>

- [SQL Database performance monitoring](https://learn.microsoft.com/azure/azure-sql/database/monitor-tune-overview)
- [Cosmos DB partition key design](https://learn.microsoft.com/azure/cosmos-db/partitioning-overview)
- [PostgreSQL performance tuning](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-query-performance-insight)
- [SQL indexing best practices](https://learn.microsoft.com/sql/relational-databases/indexes/indexes)
- [Azure SQL read scale-out](https://learn.microsoft.com/azure/azure-sql/database/read-scale-out)

</details>

---

## Monitoring Observability

**File**: `monitoring-observability.policy.yaml`
**Services**: app-insights, log-analytics, app-service, container-apps, functions, aks, api-management

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| WAF-PERF-OBS-001 | **[required]** Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key<br /><br />NEVER: NEVER deploy application compute without Application Insights — it is the primary observability tool<br />NEVER: NEVER use InstrumentationKey — always use ConnectionString (InstrumentationKey is deprecated)<br />NEVER: NEVER set sampling rate below 10% in production — too much data loss for meaningful analysis<br />NEVER: NEVER set sampling rate to 100% in production with high traffic — costs will be excessive<br />NEVER: NEVER store Application Insights connection string as a public-facing environment variable — use secrets or Key Vault references<br />NEVER: NEVER use Classic Application Insights (standalone) — always use workspace-based (LogAnalytics ingestion) | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer`, `monitoring-agent` |
| WAF-PERF-OBS-002 | **[required]** Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization<br /><br />NEVER: NEVER deploy without at minimum latency, error rate, and CPU utilization alerts<br />NEVER: NEVER set alert evaluation frequency > 15 minutes — slow detection delays incident response<br />NEVER: NEVER create alerts without an action group — silent alerts are useless<br />NEVER: NEVER use only Sev3/Sev4 for error rate alerts — failed requests should be Sev1 or Sev2<br />NEVER: NEVER set CPU alert threshold below 70% — normal load can trigger false alarms | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| WAF-PERF-OBS-003 | **[required]** Enable W3C distributed tracing with trace context propagation across all services in the request chain<br /><br />NEVER: NEVER use separate Application Insights resources for services that communicate — correlation requires shared resource or shared workspace<br />NEVER: NEVER disable W3C trace context propagation — it is the standard for distributed tracing<br />NEVER: NEVER use AI-only correlation mode — always use W3C (or AI_AND_W3C for backward compatibility)<br />NEVER: NEVER omit custom span attributes for business-relevant fields (order ID, tenant ID, user ID) | `app-developer`, `cloud-architect`, `monitoring-agent` |
| WAF-PERF-OBS-004 | **[recommended]** Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls<br /><br />NEVER: NEVER deploy without saved KQL queries for P95 latency, error rate, and throughput<br />NEVER: NEVER query across multiple time ranges in a single KQL query — use parameterized time ranges<br />NEVER: NEVER use count() without time bins — unbinned counts hide temporal patterns | `monitoring-agent`, `cloud-architect`, `qa-engineer` |
| WAF-PERF-OBS-005 | **[recommended]** Configure availability tests for public endpoints — standard URL ping test and multi-step web tests<br /><br />NEVER: NEVER deploy public-facing endpoints without availability tests<br />NEVER: NEVER test from fewer than 3 geographic locations — insufficient for reliable failure detection<br />NEVER: NEVER set availability test frequency > 10 minutes — slow detection delays incident response<br />NEVER: NEVER skip the availability alert — tests without alerts only provide historical data<br />NEVER: NEVER test internal/private endpoints with availability tests — they run from Azure global POPs<br />NEVER: NEVER use availability tests as the sole health check — they complement, not replace, internal health probes | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not deploy applications without Application Insights
  **Instead**: Enable auto-instrumentation via APPLICATIONINSIGHTS_CONNECTION_STRING on all compute resources
- **Don't**: Do not use InstrumentationKey for Application Insights configuration
  **Instead**: Use ConnectionString — InstrumentationKey is deprecated and does not support regional ingestion
- **Don't**: Do not create alerts without action groups
  **Instead**: Configure action groups with email, webhook, or Logic App receivers for all metric alerts
- **Don't**: Do not rely solely on internal health probes
  **Instead**: Add external availability tests from multiple global locations to detect network-level outages

<details><summary>References</summary>

- [Application Insights overview](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [KQL query language reference](https://learn.microsoft.com/azure/data-explorer/kusto/query/)
- [Metric alerts](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-metric-overview)
- [Distributed tracing](https://learn.microsoft.com/azure/azure-monitor/app/distributed-trace-data)
- [Availability tests](https://learn.microsoft.com/azure/azure-monitor/app/availability-overview)

</details>

---

## Networking Optimization

**File**: `networking-optimization.policy.yaml`
**Services**: front-door, cdn, app-service, api-management, traffic-manager, virtual-machines, load-balancer, virtual-network, vpn-gateway, expressroute

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| WAF-PERF-NET-001 | **[required]** Serve static content through CDN or Front Door — configure origin groups, caching, and compression for optimal delivery<br /><br />NEVER: NEVER serve static content directly from App Service or Container Apps — always use CDN/Front Door<br />NEVER: NEVER disable compression for text-based content types — it reduces transfer size by 60-80%<br />NEVER: NEVER use IgnoreQueryString for API routes — query parameters affect response content<br />NEVER: NEVER set health probe interval > 60 seconds for production origins — slow detection delays failover<br />NEVER: NEVER expose App Service directly to the internet when using Front Door — restrict access via Front Door ID header | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-PERF-NET-002 | **[recommended]** Configure connection keep-alive and HTTP/2 for App Service and API Management to reduce connection overhead<br /><br />NEVER: NEVER disable HTTP/2 unless specifically required for compatibility — it provides significant performance improvements<br />NEVER: NEVER disable alwaysOn on Standard or higher plans — cold starts add 5-30 seconds to first request<br />NEVER: NEVER set backend timeout > 120 seconds in APIM — long timeouts cause cascading failures<br />NEVER: NEVER enable WebSockets unless the application requires bidirectional communication — it consumes persistent connections | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| WAF-PERF-NET-003 | **[recommended]** Configure multi-region deployment with Traffic Manager or Front Door for latency-sensitive production workloads<br /><br />NEVER: NEVER deploy production latency-sensitive applications in a single region without explicit justification<br />NEVER: NEVER set DNS TTL > 300 seconds for multi-region deployments — slow DNS failover causes extended outages<br />NEVER: NEVER use Weighted routing for latency optimization — use Performance routing<br />NEVER: NEVER deploy multi-region without data replication strategy — compute failover without data failover is incomplete<br />NEVER: NEVER skip health probes on Traffic Manager endpoints — unhealthy origins must be removed from rotation | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-PERF-NET-004 | **[recommended]** Enable accelerated networking for production VMs and VMSS to reduce latency and increase throughput<br /><br />NEVER: NEVER deploy production VMs without accelerated networking on supported VM sizes<br />NEVER: NEVER enable accelerated networking on B-series (burstable) VMs — they do not support it<br />NEVER: NEVER enable accelerated networking on VMs with fewer than 2 vCPUs — minimum 2 vCPU required | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| WAF-PERF-NET-005 | **[recommended]** Select ExpressRoute over VPN Gateway for production workloads requiring predictable latency, high throughput, or private network connectivity<br /><br />NEVER: NEVER use VPN Gateway for production workloads requiring < 10ms latency to Azure — use ExpressRoute<br />NEVER: NEVER use ExpressRoute for dev/POC — VPN Gateway is sufficient and significantly cheaper<br />NEVER: NEVER deploy ExpressRoute without redundant circuits — single circuit is a single point of failure<br />NEVER: NEVER use Basic VPN Gateway SKU for production — it lacks active-active and zone-redundancy | `cloud-architect`, `cost-analyst`, `terraform-agent`, `bicep-agent` |

### Anti-Patterns

- **Don't**: Do not serve static content from application servers
  **Instead**: Host static content in Storage Account and serve through Front Door/CDN with edge caching
- **Don't**: Do not deploy production applications in a single region
  **Instead**: Use multi-region deployment with Traffic Manager or Front Door for latency and availability
- **Don't**: Do not use VPN Gateway for latency-sensitive production workloads
  **Instead**: Use ExpressRoute for predictable, low-latency private connectivity
- **Don't**: Do not skip accelerated networking for production VMs
  **Instead**: Enable enableAcceleratedNetworking on all D/E/F/M-series VM NICs

<details><summary>References</summary>

- [Azure Front Door routing](https://learn.microsoft.com/azure/frontdoor/front-door-routing-architecture)
- [Traffic Manager routing methods](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-routing-methods)
- [Accelerated Networking](https://learn.microsoft.com/azure/virtual-network/accelerated-networking-overview)
- [ExpressRoute overview](https://learn.microsoft.com/azure/expressroute/expressroute-introduction)
- [Multi-region web application](https://learn.microsoft.com/azure/architecture/reference-architectures/app-service-web-app/multi-region)

</details>

---
