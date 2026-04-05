# Microservices
Governance policies for Microservices

**Domain:** `integration`

### Patterns

| Name | Description |
| ---- | ----------- |
| Service-to-service auth via managed identity | Container Apps calling each other using user-assigned managed identities and DefaultAzureCredential |
| Dapr-enabled microservices | Container Apps with Dapr sidecar for service invocation, pub/sub, state, and resiliency |
| Observable microservices | All services emit OpenTelemetry traces to shared Application Insights with service.name attribution |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not hardcode service URLs in container images | Use environment variables, Dapr service invocation, or internal DNS for service discovery |
| Do not skip health probes on any microservice | Configure startup, liveness, and readiness probes with appropriate thresholds |
| Do not use synchronous calls without circuit breakers | Configure Dapr resiliency policies or application-level circuit breakers with timeouts |

### References

- [Container Apps service-to-service communication](https://learn.microsoft.com/azure/container-apps/connect-apps)
- [Container Apps Dapr integration](https://learn.microsoft.com/azure/container-apps/dapr-overview)
- [Container Apps health probes](https://learn.microsoft.com/azure/container-apps/health-probes)
- [Application Insights with Container Apps](https://learn.microsoft.com/azure/container-apps/opentelemetry-agents)
- [Dapr resiliency policies](https://docs.dapr.io/operations/resiliency/policies/)

<hr />

### Checks (15)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[CC-INT-MS-001](#CC-INT-MS-001)</span> | Required | Authenticate service-to-service calls via managed identity and RBAC — never shared keys or hardcoded tokens |
| <span style="text-wrap:nowrap;">[CC-INT-MS-001](#CC-INT-MS-001)</span> | Required | Authenticate service-to-service calls via managed identity and RBAC — never shared keys or hardcoded tokens |
| <span style="text-wrap:nowrap;">[CC-INT-MS-001](#CC-INT-MS-001)</span> | Required | Authenticate service-to-service calls via managed identity and RBAC — never shared keys or hardcoded tokens |
| <span style="text-wrap:nowrap;">[CC-INT-MS-002](#CC-INT-MS-002)</span> | Recommended | Enable Dapr sidecar for service invocation, pub/sub, and state management in Container Apps |
| <span style="text-wrap:nowrap;">[CC-INT-MS-002](#CC-INT-MS-002)</span> | Recommended | Enable Dapr sidecar for service invocation, pub/sub, and state management in Container Apps |
| <span style="text-wrap:nowrap;">[CC-INT-MS-002](#CC-INT-MS-002)</span> | Recommended | Enable Dapr sidecar for service invocation, pub/sub, and state management in Container Apps |
| <span style="text-wrap:nowrap;">[CC-INT-MS-003](#CC-INT-MS-003)</span> | Required | Configure distributed tracing with Application Insights and OpenTelemetry for all microservices |
| <span style="text-wrap:nowrap;">[CC-INT-MS-003](#CC-INT-MS-003)</span> | Required | Configure distributed tracing with Application Insights and OpenTelemetry for all microservices |
| <span style="text-wrap:nowrap;">[CC-INT-MS-003](#CC-INT-MS-003)</span> | Required | Configure distributed tracing with Application Insights and OpenTelemetry for all microservices |
| <span style="text-wrap:nowrap;">[CC-INT-MS-004](#CC-INT-MS-004)</span> | Required | Configure health checks (liveness and readiness probes) on all Container Apps and App Service instances |
| <span style="text-wrap:nowrap;">[CC-INT-MS-004](#CC-INT-MS-004)</span> | Required | Configure health checks (liveness and readiness probes) on all Container Apps and App Service instances |
| <span style="text-wrap:nowrap;">[CC-INT-MS-004](#CC-INT-MS-004)</span> | Required | Configure health checks (liveness and readiness probes) on all Container Apps and App Service instances |
| <span style="text-wrap:nowrap;">[CC-INT-MS-005](#CC-INT-MS-005)</span> | Recommended | Configure circuit breaker and retry patterns using Dapr resiliency policies |
| <span style="text-wrap:nowrap;">[CC-INT-MS-005](#CC-INT-MS-005)</span> | Recommended | Configure circuit breaker and retry patterns using Dapr resiliency policies |
| <span style="text-wrap:nowrap;">[CC-INT-MS-005](#CC-INT-MS-005)</span> | Recommended | Configure circuit breaker and retry patterns using Dapr resiliency policies |

<hr />

## CC-INT-MS-001
Authenticate service-to-service calls via managed identity and RBAC — never shared keys or hardcoded tokens

**Severity:** Required  
**Rationale:** Managed identity eliminates credential management between microservices; RBAC provides auditable access control  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.ManagedIdentity/userAssignedIdentities</span> | <span style="text-wrap:nowrap;">id-svc-*</span> | User-assigned managed identity per microservice for cross-service authentication |

<hr />

## CC-INT-MS-001
Authenticate service-to-service calls via managed identity and RBAC — never shared keys or hardcoded tokens

**Severity:** Required  
**Rationale:** Managed identity eliminates credential management between microservices; RBAC provides auditable access control  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.ManagedIdentity/userAssignedIdentities</span> | <span style="text-wrap:nowrap;">id-svc-*</span> | User-assigned managed identity per microservice for cross-service authentication |

<hr />

## CC-INT-MS-001
Authenticate service-to-service calls via managed identity and RBAC — never shared keys or hardcoded tokens

**Severity:** Required  
**Rationale:** Managed identity eliminates credential management between microservices; RBAC provides auditable access control  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Insights/components

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.ManagedIdentity/userAssignedIdentities</span> | <span style="text-wrap:nowrap;">id-svc-*</span> | User-assigned managed identity per microservice for cross-service authentication |

<hr />

## CC-INT-MS-002
Enable Dapr sidecar for service invocation, pub/sub, and state management in Container Apps

**Severity:** Recommended  
**Rationale:** Dapr provides service discovery, mTLS, pub/sub abstraction, and state management without application-level implementation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.App/managedEnvironments/daprComponents</span> | <span style="text-wrap:nowrap;">pubsub-servicebus</span> | Dapr pub/sub component backed by Azure Service Bus with managed identity |
| <span style="text-wrap:nowrap;">Microsoft.App/managedEnvironments/daprComponents</span> | <span style="text-wrap:nowrap;">statestore-cosmos</span> | Dapr state store component backed by Azure Cosmos DB with managed identity |

<hr />

## CC-INT-MS-002
Enable Dapr sidecar for service invocation, pub/sub, and state management in Container Apps

**Severity:** Recommended  
**Rationale:** Dapr provides service discovery, mTLS, pub/sub abstraction, and state management without application-level implementation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.App/managedEnvironments/daprComponents</span> | <span style="text-wrap:nowrap;">pubsub-servicebus</span> | Dapr pub/sub component backed by Azure Service Bus with managed identity |
| <span style="text-wrap:nowrap;">Microsoft.App/managedEnvironments/daprComponents</span> | <span style="text-wrap:nowrap;">statestore-cosmos</span> | Dapr state store component backed by Azure Cosmos DB with managed identity |

<hr />

## CC-INT-MS-002
Enable Dapr sidecar for service invocation, pub/sub, and state management in Container Apps

**Severity:** Recommended  
**Rationale:** Dapr provides service discovery, mTLS, pub/sub abstraction, and state management without application-level implementation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Insights/components

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.App/managedEnvironments/daprComponents</span> | <span style="text-wrap:nowrap;">pubsub-servicebus</span> | Dapr pub/sub component backed by Azure Service Bus with managed identity |
| <span style="text-wrap:nowrap;">Microsoft.App/managedEnvironments/daprComponents</span> | <span style="text-wrap:nowrap;">statestore-cosmos</span> | Dapr state store component backed by Azure Cosmos DB with managed identity |

<hr />

## CC-INT-MS-003
Configure distributed tracing with Application Insights and OpenTelemetry for all microservices

**Severity:** Required  
**Rationale:** Distributed tracing correlates requests across microservices; without it, debugging cross-service failures is impossible  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer, monitoring-agent`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/components</span> | <span style="text-wrap:nowrap;">app-insights</span> | Workspace-based Application Insights for distributed tracing and metrics |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace backing Application Insights |

<hr />

## CC-INT-MS-003
Configure distributed tracing with Application Insights and OpenTelemetry for all microservices

**Severity:** Required  
**Rationale:** Distributed tracing correlates requests across microservices; without it, debugging cross-service failures is impossible  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer, monitoring-agent`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/components</span> | <span style="text-wrap:nowrap;">app-insights</span> | Workspace-based Application Insights for distributed tracing and metrics |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace backing Application Insights |

<hr />

## CC-INT-MS-003
Configure distributed tracing with Application Insights and OpenTelemetry for all microservices

**Severity:** Required  
**Rationale:** Distributed tracing correlates requests across microservices; without it, debugging cross-service failures is impossible  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer, monitoring-agent`

### Targets

- Microsoft.Insights/components

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/components</span> | <span style="text-wrap:nowrap;">app-insights</span> | Workspace-based Application Insights for distributed tracing and metrics |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace backing Application Insights |

<hr />

## CC-INT-MS-004
Configure health checks (liveness and readiness probes) on all Container Apps and App Service instances

**Severity:** Required  
**Rationale:** Health probes enable automatic restart of unhealthy instances and prevent traffic routing to unready services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

<hr />

## CC-INT-MS-004
Configure health checks (liveness and readiness probes) on all Container Apps and App Service instances

**Severity:** Required  
**Rationale:** Health probes enable automatic restart of unhealthy instances and prevent traffic routing to unready services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## CC-INT-MS-004
Configure health checks (liveness and readiness probes) on all Container Apps and App Service instances

**Severity:** Required  
**Rationale:** Health probes enable automatic restart of unhealthy instances and prevent traffic routing to unready services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Insights/components

<hr />

## CC-INT-MS-005
Configure circuit breaker and retry patterns using Dapr resiliency policies

**Severity:** Recommended  
**Rationale:** Circuit breakers prevent cascade failures; retries with backoff handle transient errors gracefully  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

<hr />

## CC-INT-MS-005
Configure circuit breaker and retry patterns using Dapr resiliency policies

**Severity:** Recommended  
**Rationale:** Circuit breakers prevent cascade failures; retries with backoff handle transient errors gracefully  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## CC-INT-MS-005
Configure circuit breaker and retry patterns using Dapr resiliency policies

**Severity:** Recommended  
**Rationale:** Circuit breakers prevent cascade failures; retries with backoff handle transient errors gracefully  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Insights/components

<hr />
