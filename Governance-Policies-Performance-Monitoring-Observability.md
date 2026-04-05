# Monitoring Observability
Governance policies for Monitoring Observability

**Domain:** `performance`

### Patterns

| Name | Description |
| ---- | ----------- |
| Full observability stack | Application Insights (auto-instrumentation) + metric alerts (P95, errors, CPU) + distributed tracing (W3C) + saved KQL queries + availability tests |
| Three pillars of observability | Metrics (alerts, dashboards), Logs (KQL queries, saved searches), Traces (distributed tracing, service map) |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy applications without Application Insights | Enable auto-instrumentation via APPLICATIONINSIGHTS_CONNECTION_STRING on all compute resources |
| Do not use InstrumentationKey for Application Insights configuration | Use ConnectionString — InstrumentationKey is deprecated and does not support regional ingestion |
| Do not create alerts without action groups | Configure action groups with email, webhook, or Logic App receivers for all metric alerts |
| Do not rely solely on internal health probes | Add external availability tests from multiple global locations to detect network-level outages |

### References

- [Application Insights overview](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [KQL query language reference](https://learn.microsoft.com/azure/data-explorer/kusto/query/)
- [Metric alerts](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-metric-overview)
- [Distributed tracing](https://learn.microsoft.com/azure/azure-monitor/app/distributed-trace-data)
- [Availability tests](https://learn.microsoft.com/azure/azure-monitor/app/availability-overview)

<hr />

### Checks (30)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-001](#WAF-PERF-OBS-001)</span> | Required | Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-001](#WAF-PERF-OBS-001)</span> | Required | Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-001](#WAF-PERF-OBS-001)</span> | Required | Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-001](#WAF-PERF-OBS-001)</span> | Required | Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-001](#WAF-PERF-OBS-001)</span> | Required | Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-001](#WAF-PERF-OBS-001)</span> | Required | Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-002](#WAF-PERF-OBS-002)</span> | Required | Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-002](#WAF-PERF-OBS-002)</span> | Required | Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-002](#WAF-PERF-OBS-002)</span> | Required | Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-002](#WAF-PERF-OBS-002)</span> | Required | Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-002](#WAF-PERF-OBS-002)</span> | Required | Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-002](#WAF-PERF-OBS-002)</span> | Required | Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-003](#WAF-PERF-OBS-003)</span> | Required | Enable W3C distributed tracing with trace context propagation across all services in the request chain |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-003](#WAF-PERF-OBS-003)</span> | Required | Enable W3C distributed tracing with trace context propagation across all services in the request chain |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-003](#WAF-PERF-OBS-003)</span> | Required | Enable W3C distributed tracing with trace context propagation across all services in the request chain |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-003](#WAF-PERF-OBS-003)</span> | Required | Enable W3C distributed tracing with trace context propagation across all services in the request chain |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-003](#WAF-PERF-OBS-003)</span> | Required | Enable W3C distributed tracing with trace context propagation across all services in the request chain |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-003](#WAF-PERF-OBS-003)</span> | Required | Enable W3C distributed tracing with trace context propagation across all services in the request chain |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-004](#WAF-PERF-OBS-004)</span> | Recommended | Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-004](#WAF-PERF-OBS-004)</span> | Recommended | Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-004](#WAF-PERF-OBS-004)</span> | Recommended | Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-004](#WAF-PERF-OBS-004)</span> | Recommended | Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-004](#WAF-PERF-OBS-004)</span> | Recommended | Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-004](#WAF-PERF-OBS-004)</span> | Recommended | Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-005](#WAF-PERF-OBS-005)</span> | Recommended | Configure availability tests for public endpoints — standard URL ping test and multi-step web tests |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-005](#WAF-PERF-OBS-005)</span> | Recommended | Configure availability tests for public endpoints — standard URL ping test and multi-step web tests |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-005](#WAF-PERF-OBS-005)</span> | Recommended | Configure availability tests for public endpoints — standard URL ping test and multi-step web tests |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-005](#WAF-PERF-OBS-005)</span> | Recommended | Configure availability tests for public endpoints — standard URL ping test and multi-step web tests |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-005](#WAF-PERF-OBS-005)</span> | Recommended | Configure availability tests for public endpoints — standard URL ping test and multi-step web tests |
| <span style="text-wrap:nowrap;">[WAF-PERF-OBS-005](#WAF-PERF-OBS-005)</span> | Recommended | Configure availability tests for public endpoints — standard URL ping test and multi-step web tests |

<hr />

## WAF-PERF-OBS-001
Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key

**Severity:** Required  
**Rationale:** Application Insights provides request tracking, dependency tracing, and performance metrics. Connection strings support regional ingestion endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer, monitoring-agent`

### Targets

- Microsoft.Insights/components

<hr />

## WAF-PERF-OBS-001
Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key

**Severity:** Required  
**Rationale:** Application Insights provides request tracking, dependency tracing, and performance metrics. Connection strings support regional ingestion endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer, monitoring-agent`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />

## WAF-PERF-OBS-001
Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key

**Severity:** Required  
**Rationale:** Application Insights provides request tracking, dependency tracing, and performance metrics. Connection strings support regional ingestion endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer, monitoring-agent`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-PERF-OBS-001
Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key

**Severity:** Required  
**Rationale:** Application Insights provides request tracking, dependency tracing, and performance metrics. Connection strings support regional ingestion endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer, monitoring-agent`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-PERF-OBS-001
Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key

**Severity:** Required  
**Rationale:** Application Insights provides request tracking, dependency tracing, and performance metrics. Connection strings support regional ingestion endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer, monitoring-agent`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-PERF-OBS-001
Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key

**Severity:** Required  
**Rationale:** Application Insights provides request tracking, dependency tracing, and performance metrics. Connection strings support regional ingestion endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer, monitoring-agent`

### Targets

- Microsoft.ApiManagement/service

<hr />

## WAF-PERF-OBS-002
Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization

**Severity:** Required  
**Rationale:** Metric alerts provide proactive notification before performance degradation becomes user-visible; without alerts, issues are discovered by users  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/components

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for alert notifications — required for metric alerts to trigger email/webhook/Logic App notifications |

<hr />

## WAF-PERF-OBS-002
Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization

**Severity:** Required  
**Rationale:** Metric alerts provide proactive notification before performance degradation becomes user-visible; without alerts, issues are discovered by users  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.OperationalInsights/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for alert notifications — required for metric alerts to trigger email/webhook/Logic App notifications |

<hr />

## WAF-PERF-OBS-002
Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization

**Severity:** Required  
**Rationale:** Metric alerts provide proactive notification before performance degradation becomes user-visible; without alerts, issues are discovered by users  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for alert notifications — required for metric alerts to trigger email/webhook/Logic App notifications |

<hr />

## WAF-PERF-OBS-002
Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization

**Severity:** Required  
**Rationale:** Metric alerts provide proactive notification before performance degradation becomes user-visible; without alerts, issues are discovered by users  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for alert notifications — required for metric alerts to trigger email/webhook/Logic App notifications |

<hr />

## WAF-PERF-OBS-002
Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization

**Severity:** Required  
**Rationale:** Metric alerts provide proactive notification before performance degradation becomes user-visible; without alerts, issues are discovered by users  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.ContainerService/managedClusters

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for alert notifications — required for metric alerts to trigger email/webhook/Logic App notifications |

<hr />

## WAF-PERF-OBS-002
Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization

**Severity:** Required  
**Rationale:** Metric alerts provide proactive notification before performance degradation becomes user-visible; without alerts, issues are discovered by users  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.ApiManagement/service

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for alert notifications — required for metric alerts to trigger email/webhook/Logic App notifications |

<hr />

## WAF-PERF-OBS-003
Enable W3C distributed tracing with trace context propagation across all services in the request chain

**Severity:** Required  
**Rationale:** Without distributed tracing, diagnosing performance issues in microservices requires correlating logs across multiple systems manually. W3C traceparent header provides automatic correlation  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/components

<hr />

## WAF-PERF-OBS-003
Enable W3C distributed tracing with trace context propagation across all services in the request chain

**Severity:** Required  
**Rationale:** Without distributed tracing, diagnosing performance issues in microservices requires correlating logs across multiple systems manually. W3C traceparent header provides automatic correlation  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, monitoring-agent`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />

## WAF-PERF-OBS-003
Enable W3C distributed tracing with trace context propagation across all services in the request chain

**Severity:** Required  
**Rationale:** Without distributed tracing, diagnosing performance issues in microservices requires correlating logs across multiple systems manually. W3C traceparent header provides automatic correlation  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-PERF-OBS-003
Enable W3C distributed tracing with trace context propagation across all services in the request chain

**Severity:** Required  
**Rationale:** Without distributed tracing, diagnosing performance issues in microservices requires correlating logs across multiple systems manually. W3C traceparent header provides automatic correlation  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, monitoring-agent`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-PERF-OBS-003
Enable W3C distributed tracing with trace context propagation across all services in the request chain

**Severity:** Required  
**Rationale:** Without distributed tracing, diagnosing performance issues in microservices requires correlating logs across multiple systems manually. W3C traceparent header provides automatic correlation  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, monitoring-agent`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-PERF-OBS-003
Enable W3C distributed tracing with trace context propagation across all services in the request chain

**Severity:** Required  
**Rationale:** Without distributed tracing, diagnosing performance issues in microservices requires correlating logs across multiple systems manually. W3C traceparent header provides automatic correlation  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, monitoring-agent`

### Targets

- Microsoft.ApiManagement/service

<hr />

## WAF-PERF-OBS-004
Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls

**Severity:** Recommended  
**Rationale:** Pre-built KQL queries enable rapid diagnosis during incidents; without them, engineers spend 15-30 minutes writing queries instead of investigating  
**Agents:** `monitoring-agent, cloud-architect, qa-engineer`

### Targets

- Microsoft.Insights/components

<hr />

## WAF-PERF-OBS-004
Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls

**Severity:** Recommended  
**Rationale:** Pre-built KQL queries enable rapid diagnosis during incidents; without them, engineers spend 15-30 minutes writing queries instead of investigating  
**Agents:** `monitoring-agent, cloud-architect, qa-engineer`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />

## WAF-PERF-OBS-004
Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls

**Severity:** Recommended  
**Rationale:** Pre-built KQL queries enable rapid diagnosis during incidents; without them, engineers spend 15-30 minutes writing queries instead of investigating  
**Agents:** `monitoring-agent, cloud-architect, qa-engineer`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-PERF-OBS-004
Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls

**Severity:** Recommended  
**Rationale:** Pre-built KQL queries enable rapid diagnosis during incidents; without them, engineers spend 15-30 minutes writing queries instead of investigating  
**Agents:** `monitoring-agent, cloud-architect, qa-engineer`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-PERF-OBS-004
Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls

**Severity:** Recommended  
**Rationale:** Pre-built KQL queries enable rapid diagnosis during incidents; without them, engineers spend 15-30 minutes writing queries instead of investigating  
**Agents:** `monitoring-agent, cloud-architect, qa-engineer`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-PERF-OBS-004
Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls

**Severity:** Recommended  
**Rationale:** Pre-built KQL queries enable rapid diagnosis during incidents; without them, engineers spend 15-30 minutes writing queries instead of investigating  
**Agents:** `monitoring-agent, cloud-architect, qa-engineer`

### Targets

- Microsoft.ApiManagement/service

<hr />

## WAF-PERF-OBS-005
Configure availability tests for public endpoints — standard URL ping test and multi-step web tests

**Severity:** Recommended  
**Rationale:** Availability tests detect outages from external perspective (outside Azure network); internal health checks may pass while external access fails  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/components

<hr />

## WAF-PERF-OBS-005
Configure availability tests for public endpoints — standard URL ping test and multi-step web tests

**Severity:** Recommended  
**Rationale:** Availability tests detect outages from external perspective (outside Azure network); internal health checks may pass while external access fails  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />

## WAF-PERF-OBS-005
Configure availability tests for public endpoints — standard URL ping test and multi-step web tests

**Severity:** Recommended  
**Rationale:** Availability tests detect outages from external perspective (outside Azure network); internal health checks may pass while external access fails  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-PERF-OBS-005
Configure availability tests for public endpoints — standard URL ping test and multi-step web tests

**Severity:** Recommended  
**Rationale:** Availability tests detect outages from external perspective (outside Azure network); internal health checks may pass while external access fails  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-PERF-OBS-005
Configure availability tests for public endpoints — standard URL ping test and multi-step web tests

**Severity:** Recommended  
**Rationale:** Availability tests detect outages from external perspective (outside Azure network); internal health checks may pass while external access fails  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-PERF-OBS-005
Configure availability tests for public endpoints — standard URL ping test and multi-step web tests

**Severity:** Recommended  
**Rationale:** Availability tests detect outages from external perspective (outside Azure network); internal health checks may pass while external access fails  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.ApiManagement/service

<hr />
