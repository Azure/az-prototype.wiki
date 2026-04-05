# App Insights
Governance policies for App Insights

**Domain:** `azure-monitoring`

### Patterns

| Name | Description |
| ---- | ----------- |
| Application Insights linked to Log Analytics | Workspace-based Application Insights with connection string output for app configuration |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not create classic Application Insights without WorkspaceResourceId | Always set WorkspaceResourceId to link to Log Analytics Workspace |
| Do not use API version 2024-03-01 for Microsoft.Insights/components | Use API version 2020-02-02 which is the current stable version |
| Do not include publicNetworkAccess properties on Application Insights 2020-02-02 | Control network access via the linked Log Analytics Workspace and Azure Monitor Private Link Scope |
| Do not use InstrumentationKey for new integrations | Use ConnectionString which includes the ingestion endpoint and is forward-compatible |

### References

- [Application Insights overview](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [Workspace-based Application Insights](https://learn.microsoft.com/azure/azure-monitor/app/create-workspace-resource)
- [Application Insights sampling](https://learn.microsoft.com/azure/azure-monitor/app/sampling-classic-api)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-AI-001](#AZ-AI-001)</span> | Required | Create Application Insights linked to Log Analytics Workspace with workspace-based mode |
| <span style="text-wrap:nowrap;">[AZ-AI-002](#AZ-AI-002)</span> | Required | Link Application Insights to Log Analytics Workspace via WorkspaceResourceId |
| <span style="text-wrap:nowrap;">[AZ-AI-003](#AZ-AI-003)</span> | Recommended | Set SamplingPercentage to 100 for POC, reduce for high-traffic production |
| <span style="text-wrap:nowrap;">[AZ-AI-004](#AZ-AI-004)</span> | Recommended | Output ConnectionString for downstream app configuration |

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
