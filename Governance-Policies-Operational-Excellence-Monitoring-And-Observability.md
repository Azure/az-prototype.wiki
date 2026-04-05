# Monitoring &amp; Observability
Governance policies for Monitoring Observability

**Domain:** `performance`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Full observability stack</td><td>Application Insights (auto-instrumentation) + metric alerts (P95, errors, CPU) + distributed tracing (W3C) + saved KQL queries + availability tests</td></tr>
<tr><td>Three pillars of observability</td><td>Metrics (alerts, dashboards), Logs (KQL queries, saved searches), Traces (distributed tracing, service map)</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy applications without Application Insights</td><td>Enable auto-instrumentation via APPLICATIONINSIGHTS_CONNECTION_STRING on all compute resources</td></tr>
<tr><td>Do not use InstrumentationKey for Application Insights configuration</td><td>Use ConnectionString — InstrumentationKey is deprecated and does not support regional ingestion</td></tr>
<tr><td>Do not create alerts without action groups</td><td>Configure action groups with email, webhook, or Logic App receivers for all metric alerts</td></tr>
<tr><td>Do not rely solely on internal health probes</td><td>Add external availability tests from multiple global locations to detect network-level outages</td></tr>
</tbody>
</table>

### References

- [Application Insights overview](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [KQL query language reference](https://learn.microsoft.com/azure/data-explorer/kusto/query/)
- [Metric alerts](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-metric-overview)
- [Distributed tracing](https://learn.microsoft.com/azure/azure-monitor/app/distributed-trace-data)
- [Availability tests](https://learn.microsoft.com/azure/azure-monitor/app/availability-overview)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-PERF-OBS-001">WAF-PERF-OBS-001</a></td><td>Required</td><td>Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key</td></tr>
<tr><td><a href="#WAF-PERF-OBS-002">WAF-PERF-OBS-002</a></td><td>Required</td><td>Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization</td></tr>
<tr><td><a href="#WAF-PERF-OBS-003">WAF-PERF-OBS-003</a></td><td>Required</td><td>Enable W3C distributed tracing with trace context propagation across all services in the request chain</td></tr>
<tr><td><a href="#WAF-PERF-OBS-004">WAF-PERF-OBS-004</a></td><td>Recommended</td><td>Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls</td></tr>
<tr><td><a href="#WAF-PERF-OBS-005">WAF-PERF-OBS-005</a></td><td>Recommended</td><td>Configure availability tests for public endpoints — standard URL ping test and multi-step web tests</td></tr>
</tbody>
</table>

<hr />

## WAF-PERF-OBS-001
Configure Application Insights with auto-instrumentation for .NET, Python, and Node.js — use connection string, not instrumentation key

**Severity:** Required  
**Rationale:** Application Insights provides request tracking, dependency tracing, and performance metrics. Connection strings support regional ingestion endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer, monitoring-agent`

### Targets

- Microsoft.Insights/components
- Microsoft.OperationalInsights/workspaces
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.ContainerService/managedClusters
- Microsoft.ApiManagement/service

<hr />

## WAF-PERF-OBS-002
Configure custom metric alerts for key performance indicators — P95 latency, error rate, throughput, and resource utilization

**Severity:** Required  
**Rationale:** Metric alerts provide proactive notification before performance degradation becomes user-visible; without alerts, issues are discovered by users  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/components
- Microsoft.OperationalInsights/workspaces
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.ContainerService/managedClusters
- Microsoft.ApiManagement/service

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/actionGroups</td><td>ag-ops</td><td>Action group for alert notifications — required for metric alerts to trigger email/webhook/Logic App notifications</td></tr>
</tbody>
</table>

<hr />

## WAF-PERF-OBS-003
Enable W3C distributed tracing with trace context propagation across all services in the request chain

**Severity:** Required  
**Rationale:** Without distributed tracing, diagnosing performance issues in microservices requires correlating logs across multiple systems manually. W3C traceparent header provides automatic correlation  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/components
- Microsoft.OperationalInsights/workspaces
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.ContainerService/managedClusters
- Microsoft.ApiManagement/service

<hr />

## WAF-PERF-OBS-004
Create standard KQL queries for performance monitoring — P95 latency, error rates, throughput, and slow dependency calls

**Severity:** Recommended  
**Rationale:** Pre-built KQL queries enable rapid diagnosis during incidents; without them, engineers spend 15-30 minutes writing queries instead of investigating  
**Agents:** `monitoring-agent, cloud-architect, qa-engineer`

### Targets

- Microsoft.Insights/components
- Microsoft.OperationalInsights/workspaces
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.ContainerService/managedClusters
- Microsoft.ApiManagement/service

<hr />

## WAF-PERF-OBS-005
Configure availability tests for public endpoints — standard URL ping test and multi-step web tests

**Severity:** Recommended  
**Rationale:** Availability tests detect outages from external perspective (outside Azure network); internal health checks may pass while external access fails  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/components
- Microsoft.OperationalInsights/workspaces
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.ContainerService/managedClusters
- Microsoft.ApiManagement/service

<hr />
