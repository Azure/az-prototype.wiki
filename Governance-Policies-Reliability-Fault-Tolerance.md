# Fault Tolerance
Governance policies for Fault Tolerance

**Domain:** `reliability`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Circuit breaker with retry composition</td><td>Compose circuit breaker and retry policies correctly: retry wraps the circuit breaker, so transient failures are retried but sustained failures trip the circuit.</td></tr>
<tr><td>Competing consumers pattern</td><td>Scale consumers independently from producers using queue-based load leveling.  Multiple consumers process from the same queue concurrently, each handling one message at a time.</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Making synchronous calls to external services without timeout or circuit breaker</td><td>Wrap all external calls with circuit breaker + retry + timeout using Polly, resilience4j, or Dapr</td></tr>
<tr><td>Deploying containers without CPU and memory resource limits</td><td>Set explicit CPU and memory limits on every container to prevent resource starvation</td></tr>
<tr><td>Processing bursty workloads synchronously without a message queue</td><td>Use Service Bus or Event Hub as a buffer between producers and consumers</td></tr>
<tr><td>Hardcoding feature flags in application code</td><td>Use Azure App Configuration for centralized feature flag management with instant toggle capability</td></tr>
<tr><td>Using Service Bus connection strings instead of managed identity</td><td>Disable local auth (disableLocalAuth: true) and use RBAC with managed identity</td></tr>
<tr><td>Deploying AKS workloads without Pod Disruption Budgets</td><td>Create PDBs with minAvailable or maxUnavailable to protect availability during voluntary disruptions</td></tr>
</tbody>
</table>

### References

- [Azure Well-Architected Framework — Design for resilience](https://learn.microsoft.com/azure/well-architected/reliability/design-resiliency)
- [Circuit breaker pattern](https://learn.microsoft.com/azure/architecture/patterns/circuit-breaker)
- [Retry pattern with exponential backoff](https://learn.microsoft.com/azure/architecture/patterns/retry)
- [Bulkhead pattern](https://learn.microsoft.com/azure/architecture/patterns/bulkhead)
- [Queue-based load leveling pattern](https://learn.microsoft.com/azure/architecture/patterns/queue-based-load-leveling)
- [Graceful degradation pattern](https://learn.microsoft.com/azure/architecture/patterns/graceful-degradation)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-REL-FT-001">WAF-REL-FT-001</a></td><td>Required</td><td>Implement the circuit breaker pattern for ALL external service calls. Circuit breakers prevent cascading failures by stopping calls to a failing dependency after a threshold of consecutive errors.  Use Dapr resiliency policies for Container Apps, Polly for .NET applications, resilience4j for Java, and APIM circuit breaker policy for API gateway-level protection.  Every circuit breaker MUST define: failure threshold, open duration (timeout), and half-open probe count.</td></tr>
<tr><td><a href="#WAF-REL-FT-002">WAF-REL-FT-002</a></td><td>Required</td><td>Configure retry policies with exponential backoff and jitter for ALL external service calls.  Azure SDK clients have built-in retry policies — configure them explicitly rather than relying on defaults. For custom HTTP calls, implement exponential backoff with jitter to avoid thundering herd effects.  Maximum retry count MUST be bounded (3-5 retries).  Base delay MUST start at 1-2 seconds. Jitter MUST be added to prevent synchronized retries.</td></tr>
<tr><td><a href="#WAF-REL-FT-003">WAF-REL-FT-003</a></td><td>Required</td><td>Implement bulkhead isolation to prevent a single failing component from consuming all system resources.  Container Apps and AKS MUST have resource limits (CPU/memory) per container.  AKS MUST have Pod Disruption Budgets (PDBs) to ensure minimum availability during voluntary disruptions.  Thread pools and connection pools MUST be bounded.  Separate critical and non-critical workloads into different compute instances.</td></tr>
<tr><td><a href="#WAF-REL-FT-004">WAF-REL-FT-004</a></td><td>Recommended</td><td>Implement graceful degradation patterns so that partial failures do not cause total service unavailability.  Use feature flags to disable non-critical features when dependencies fail.  Configure fallback endpoints and cached responses.  Implement degraded mode that serves stale data or reduced functionality rather than returning errors.  Azure App Configuration with feature filters provides centralized feature flag management.</td></tr>
<tr><td><a href="#WAF-REL-FT-005">WAF-REL-FT-005</a></td><td>Required</td><td>Use queue-based load leveling for all workloads with variable or bursty traffic patterns.  Place Service Bus queues or Event Hubs between producers and consumers to absorb traffic spikes and decouple processing rate from arrival rate.  Service Bus Premium tier provides zone redundancy, large message support, and FIFO ordering.  Event Hubs is for high-throughput streaming (millions of events/sec).  NEVER process high-volume workloads synchronously without a buffer.</td></tr>
</tbody>
</table>

<hr />

## WAF-REL-FT-001
Implement the circuit breaker pattern for ALL external service calls. Circuit breakers prevent cascading failures by stopping calls to a failing dependency after a threshold of consecutive errors.  Use Dapr resiliency policies for Container Apps, Polly for .NET applications, resilience4j for Java, and APIM circuit breaker policy for API gateway-level protection.  Every circuit breaker MUST define: failure threshold, open duration (timeout), and half-open probe count.

**Severity:** Required  
**Rationale:** Without circuit breakers, a single failing dependency causes all callers to block on timeout, exhausting connection pools and thread pools, which cascades failure to the entire system.  Circuit breakers fail fast, preserve resources, and allow recovery.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.ContainerService/managedClusters
- Microsoft.ApiManagement/service
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Cache/redis
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Sql/servers/databases
- Microsoft.Network/loadBalancers
- Microsoft.Network/applicationGateways

<hr />

## WAF-REL-FT-002
Configure retry policies with exponential backoff and jitter for ALL external service calls.  Azure SDK clients have built-in retry policies — configure them explicitly rather than relying on defaults. For custom HTTP calls, implement exponential backoff with jitter to avoid thundering herd effects.  Maximum retry count MUST be bounded (3-5 retries).  Base delay MUST start at 1-2 seconds. Jitter MUST be added to prevent synchronized retries.

**Severity:** Required  
**Rationale:** Transient failures (network glitches, throttling, brief service restarts) are inevitable in distributed systems.  Without retry, every transient failure becomes a user-visible error.  Without backoff, rapid retries overwhelm the recovering service.  Without jitter, synchronized retries from multiple clients create load spikes.  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.ContainerService/managedClusters
- Microsoft.ApiManagement/service
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Cache/redis
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Sql/servers/databases
- Microsoft.Network/loadBalancers
- Microsoft.Network/applicationGateways

<hr />

## WAF-REL-FT-003
Implement bulkhead isolation to prevent a single failing component from consuming all system resources.  Container Apps and AKS MUST have resource limits (CPU/memory) per container.  AKS MUST have Pod Disruption Budgets (PDBs) to ensure minimum availability during voluntary disruptions.  Thread pools and connection pools MUST be bounded.  Separate critical and non-critical workloads into different compute instances.

**Severity:** Required  
**Rationale:** Without bulkhead isolation, a single runaway process can consume all CPU/memory, starving healthy workloads.  Connection pool exhaustion from one dependency blocks all other outbound calls. PDBs prevent Kubernetes evictions from violating availability requirements.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.ContainerService/managedClusters
- Microsoft.ApiManagement/service
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Cache/redis
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Sql/servers/databases
- Microsoft.Network/loadBalancers
- Microsoft.Network/applicationGateways

<hr />

## WAF-REL-FT-004
Implement graceful degradation patterns so that partial failures do not cause total service unavailability.  Use feature flags to disable non-critical features when dependencies fail.  Configure fallback endpoints and cached responses.  Implement degraded mode that serves stale data or reduced functionality rather than returning errors.  Azure App Configuration with feature filters provides centralized feature flag management.

**Severity:** Recommended  
**Rationale:** Users prefer a degraded experience over a complete outage.  If the recommendation engine fails, the e-commerce site should still show products without recommendations — not return a 500 error. Feature flags enable instant degradation without redeployment.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.ContainerService/managedClusters
- Microsoft.ApiManagement/service
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Cache/redis
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Sql/servers/databases
- Microsoft.Network/loadBalancers
- Microsoft.Network/applicationGateways

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-resource</td><td>Private endpoint for App Configuration (groupId: configurationStores)</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.azconfig.io</td><td>Private DNS zone privatelink.azconfig.io for App Configuration private endpoint</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-resource</td><td>Diagnostic settings for App Configuration audit and request logs</td></tr>
</tbody>
</table>

<hr />

## WAF-REL-FT-005
Use queue-based load leveling for all workloads with variable or bursty traffic patterns.  Place Service Bus queues or Event Hubs between producers and consumers to absorb traffic spikes and decouple processing rate from arrival rate.  Service Bus Premium tier provides zone redundancy, large message support, and FIFO ordering.  Event Hubs is for high-throughput streaming (millions of events/sec).  NEVER process high-volume workloads synchronously without a buffer.

**Severity:** Required  
**Rationale:** Synchronous processing of bursty traffic causes cascading failures when arrival rate exceeds processing capacity.  Queues absorb spikes, enable independent scaling of producers and consumers, and provide at-least-once delivery guarantees.  Without queues, every traffic spike risks service overload and data loss.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.ContainerService/managedClusters
- Microsoft.ApiManagement/service
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Cache/redis
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Sql/servers/databases
- Microsoft.Network/loadBalancers
- Microsoft.Network/applicationGateways

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.ServiceBus/namespaces/queues</td><td>sb-namespace</td><td>Dead-letter queue (automatic sub-queue) — monitor for poison messages</td></tr>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-resource</td><td>Private endpoint for Service Bus / Event Hub namespace</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-metrics</td><td>Diagnostic settings for queue depth, dead-letter count, and throughput metrics</td></tr>
</tbody>
</table>

<hr />
