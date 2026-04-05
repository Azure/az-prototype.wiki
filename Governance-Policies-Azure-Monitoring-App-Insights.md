# App Insights
Governance policies for App Insights

**Domain:** `azure-monitoring`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Application Insights linked to Log Analytics</td><td>Workspace-based Application Insights with connection string output for app configuration</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not create classic Application Insights without WorkspaceResourceId</td><td>Always set WorkspaceResourceId to link to Log Analytics Workspace</td></tr>
<tr><td>Do not use API version 2024-03-01 for Microsoft.Insights/components</td><td>Use API version 2020-02-02 which is the current stable version</td></tr>
<tr><td>Do not include publicNetworkAccess properties on Application Insights 2020-02-02</td><td>Control network access via the linked Log Analytics Workspace and Azure Monitor Private Link Scope</td></tr>
<tr><td>Do not use InstrumentationKey for new integrations</td><td>Use ConnectionString which includes the ingestion endpoint and is forward-compatible</td></tr>
</tbody>
</table>

### References

- [Application Insights overview](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [Workspace-based Application Insights](https://learn.microsoft.com/azure/azure-monitor/app/create-workspace-resource)
- [Application Insights sampling](https://learn.microsoft.com/azure/azure-monitor/app/sampling-classic-api)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-AI-001">AZ-AI-001</a></td><td>Required</td><td>Create Application Insights linked to Log Analytics Workspace with workspace-based mode</td></tr>
<tr><td><a href="#AZ-AI-002">AZ-AI-002</a></td><td>Required</td><td>Link Application Insights to Log Analytics Workspace via WorkspaceResourceId</td></tr>
<tr><td><a href="#AZ-AI-003">AZ-AI-003</a></td><td>Recommended</td><td>Set SamplingPercentage to 100 for POC, reduce for high-traffic production</td></tr>
<tr><td><a href="#AZ-AI-004">AZ-AI-004</a></td><td>Recommended</td><td>Output ConnectionString for downstream app configuration</td></tr>
</tbody>
</table>

<hr />

## AZ-AI-001
Create Application Insights linked to Log Analytics Workspace with workspace-based mode

**Severity:** Required  
**Rationale:** Workspace-based Application Insights is the current model; classic mode is deprecated. WorkspaceResourceId links telemetry to Log Analytics for unified querying  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/components

<hr />

## AZ-AI-002
Link Application Insights to Log Analytics Workspace via WorkspaceResourceId

**Severity:** Required  
**Rationale:** Without WorkspaceResourceId, Application Insights creates in classic mode which is deprecated and lacks unified query support  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Insights/components

<hr />

## AZ-AI-003
Set SamplingPercentage to 100 for POC, reduce for high-traffic production

**Severity:** Recommended  
**Rationale:** Full sampling captures all telemetry for debugging; reduce to 10-50% for high-volume production to control costs  
**Agents:** `cloud-architect, monitoring-agent, cost-analyst`

### Targets

- Microsoft.Insights/components

<hr />

## AZ-AI-004
Output ConnectionString for downstream app configuration

**Severity:** Recommended  
**Rationale:** Compute resources need the connection string to send telemetry; prefer ConnectionString over InstrumentationKey  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Insights/components

<hr />
