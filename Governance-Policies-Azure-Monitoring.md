# Azure Monitoring Policies

**3 services, 11 rules**

---

## Action Groups

**File**: `action-groups.policy.yaml`
**Services**: action-groups

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-AG-001 | **[required]** Create action groups with email and webhook notification channels for critical alerts<br /><br />NEVER: Do not create action groups without at least one notification receiver<br />NEVER: Do not hardcode webhook URIs in templates — use Key Vault references or parameters<br />NEVER: Do not use personal email addresses — use distribution lists or shared mailboxes<br />NEVER: Do not disable action groups without documenting the reason | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-AG-002 | **[required]** Use Common Alert Schema for all receivers<br /><br />NEVER: Do not set useCommonAlertSchema to false — non-standard payloads require custom parsing per alert type | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-AG-003 | **[required]** Create metric alerts for critical resource health indicators<br /><br />NEVER: Do not create alerts without action groups — unnotified alerts are useless<br />NEVER: Do not set severity to 4 (Verbose) for critical metrics — use 0 (Critical) or 1 (Error) | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-AG-004 | **[recommended]** Create activity log alerts for subscription-level administrative events<br /><br />NEVER: Do not alert on all activity log events — filter to specific critical operations | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not deploy monitoring without action groups
  **Instead**: Create action groups first, then link them to all alert rules
- **Don't**: Do not use personal email addresses in action groups
  **Instead**: Use distribution lists or team mailboxes for reliable notification delivery

<details><summary>References</summary>

- [Action groups documentation](https://learn.microsoft.com/azure/azure-monitor/alerts/action-groups)
- [Common Alert Schema](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-common-schema)

</details>

---

## App Insights

**File**: `app-insights.policy.yaml`
**Services**: application-insights

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-AI-001 | **[required]** Create Application Insights linked to Log Analytics Workspace with workspace-based mode<br /><br />NEVER: NEVER use API version 2024-03-01 — it does not exist for Microsoft.Insights/components<br />NEVER: NEVER create classic (non-workspace-based) Application Insights — always set WorkspaceResourceId<br />NEVER: NEVER include publicNetworkAccessForIngestion or publicNetworkAccessForQuery on Microsoft.Insights/components@2020-02-02 — these properties are NOT supported on this API version<br />NEVER: NEVER use InstrumentationKey for new integrations — use ConnectionString instead | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-AI-002 | **[required]** Link Application Insights to Log Analytics Workspace via WorkspaceResourceId | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-AI-003 | **[recommended]** Set SamplingPercentage to 100 for POC, reduce for high-traffic production | `cloud-architect`, `monitoring-agent`, `cost-analyst` |
| AZ-AI-004 | **[recommended]** Output ConnectionString for downstream app configuration | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not create classic Application Insights without WorkspaceResourceId
  **Instead**: Always set WorkspaceResourceId to link to Log Analytics Workspace
- **Don't**: Do not use API version 2024-03-01 for Microsoft.Insights/components
  **Instead**: Use API version 2020-02-02 which is the current stable version
- **Don't**: Do not include publicNetworkAccess properties on Application Insights 2020-02-02
  **Instead**: Control network access via the linked Log Analytics Workspace and Azure Monitor Private Link Scope
- **Don't**: Do not use InstrumentationKey for new integrations
  **Instead**: Use ConnectionString which includes the ingestion endpoint and is forward-compatible

<details><summary>References</summary>

- [Application Insights overview](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [Workspace-based Application Insights](https://learn.microsoft.com/azure/azure-monitor/app/create-workspace-resource)
- [Application Insights sampling](https://learn.microsoft.com/azure/azure-monitor/app/sampling-classic-api)

</details>

---

## Log Analytics

**File**: `log-analytics.policy.yaml`
**Services**: log-analytics

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-LA-001 | **[required]** Create Log Analytics Workspace with PerGB2018 SKU and appropriate retention<br /><br />NEVER: NEVER use Free SKU for production or shared workspaces — use PerGB2018<br />NEVER: NEVER set retentionInDays below 30 for compliance-sensitive workloads<br />NEVER: NEVER set publicNetworkAccessForIngestion to Enabled when private endpoints are available<br />NEVER: NEVER set publicNetworkAccessForQuery to Enabled when private endpoints are available | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-LA-002 | **[required]** Output workspace ID and customer ID for downstream diagnostic settings | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-LA-003 | **[recommended]** Set retention to 30 days for POC, 90 days for production | `cloud-architect`, `cost-analyst` |

### Anti-Patterns

- **Don't**: Do not deploy resources without routing diagnostics to Log Analytics
  **Instead**: Create diagnostic settings on every PaaS resource pointing to the shared workspace
- **Don't**: Do not use Free SKU for shared workspaces
  **Instead**: Use PerGB2018 for predictable pricing and full feature set

<details><summary>References</summary>

- [Log Analytics workspace overview](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-workspace-overview)
- [Azure Monitor private link](https://learn.microsoft.com/azure/azure-monitor/logs/private-link-security)
- [Log Analytics pricing](https://learn.microsoft.com/azure/azure-monitor/logs/cost-logs)

</details>

---
