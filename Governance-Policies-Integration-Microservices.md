# Microservices
Governance policies for Microservices

**Domain:** `integration`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Service-to-service auth via managed identity</td><td>Container Apps calling each other using user-assigned managed identities and DefaultAzureCredential</td></tr>
<tr><td>Dapr-enabled microservices</td><td>Container Apps with Dapr sidecar for service invocation, pub/sub, state, and resiliency</td></tr>
<tr><td>Observable microservices</td><td>All services emit OpenTelemetry traces to shared Application Insights with service.name attribution</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not hardcode service URLs in container images</td><td>Use environment variables, Dapr service invocation, or internal DNS for service discovery</td></tr>
<tr><td>Do not skip health probes on any microservice</td><td>Configure startup, liveness, and readiness probes with appropriate thresholds</td></tr>
<tr><td>Do not use synchronous calls without circuit breakers</td><td>Configure Dapr resiliency policies or application-level circuit breakers with timeouts</td></tr>
</tbody>
</table>

### References

- [Container Apps service-to-service communication](https://learn.microsoft.com/azure/container-apps/connect-apps)
- [Container Apps Dapr integration](https://learn.microsoft.com/azure/container-apps/dapr-overview)
- [Container Apps health probes](https://learn.microsoft.com/azure/container-apps/health-probes)
- [Application Insights with Container Apps](https://learn.microsoft.com/azure/container-apps/opentelemetry-agents)
- [Dapr resiliency policies](https://docs.dapr.io/operations/resiliency/policies/)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#CC-INT-MS-001">CC-INT-MS-001</a></td><td>Required</td><td>Authenticate service-to-service calls via managed identity and RBAC — never shared keys or hardcoded tokens</td></tr>
<tr><td><a href="#CC-INT-MS-002">CC-INT-MS-002</a></td><td>Recommended</td><td>Enable Dapr sidecar for service invocation, pub/sub, and state management in Container Apps</td></tr>
<tr><td><a href="#CC-INT-MS-003">CC-INT-MS-003</a></td><td>Required</td><td>Configure distributed tracing with Application Insights and OpenTelemetry for all microservices</td></tr>
<tr><td><a href="#CC-INT-MS-004">CC-INT-MS-004</a></td><td>Required</td><td>Configure health checks (liveness and readiness probes) on all Container Apps and App Service instances</td></tr>
<tr><td><a href="#CC-INT-MS-005">CC-INT-MS-005</a></td><td>Recommended</td><td>Configure circuit breaker and retry patterns using Dapr resiliency policies</td></tr>
</tbody>
</table>

<hr />

## CC-INT-MS-001
Authenticate service-to-service calls via managed identity and RBAC — never shared keys or hardcoded tokens

**Severity:** Required  
**Rationale:** Managed identity eliminates credential management between microservices; RBAC provides auditable access control  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.Insights/components

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.ManagedIdentity/userAssignedIdentities</td><td>id-svc-*</td><td>User-assigned managed identity per microservice for cross-service authentication</td></tr>
</tbody>
</table>

<hr />

## CC-INT-MS-002
Enable Dapr sidecar for service invocation, pub/sub, and state management in Container Apps

**Severity:** Recommended  
**Rationale:** Dapr provides service discovery, mTLS, pub/sub abstraction, and state management without application-level implementation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.Insights/components

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.App/managedEnvironments/daprComponents</td><td>pubsub-servicebus</td><td>Dapr pub/sub component backed by Azure Service Bus with managed identity</td></tr>
</tbody>
</table>

<hr />

## CC-INT-MS-003
Configure distributed tracing with Application Insights and OpenTelemetry for all microservices

**Severity:** Required  
**Rationale:** Distributed tracing correlates requests across microservices; without it, debugging cross-service failures is impossible  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer, monitoring-agent`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.Insights/components

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/components</td><td>app-insights</td><td>Workspace-based Application Insights for distributed tracing and metrics</td></tr>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace backing Application Insights</td></tr>
</tbody>
</table>

<hr />

## CC-INT-MS-004
Configure health checks (liveness and readiness probes) on all Container Apps and App Service instances

**Severity:** Required  
**Rationale:** Health probes enable automatic restart of unhealthy instances and prevent traffic routing to unready services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.Insights/components

<hr />

## CC-INT-MS-005
Configure circuit breaker and retry patterns using Dapr resiliency policies

**Severity:** Recommended  
**Rationale:** Circuit breakers prevent cascade failures; retries with backoff handle transient errors gracefully  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.Insights/components

<hr />
