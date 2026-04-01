# Azure Monitoring Policies

**3 services, 11 rules**

---

## Action Groups

**File**: `action-groups.policy.yaml`
**Services**: action-groups

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| AG-001 | required | Create action groups with email and webhook notification channels for critical alerts |
| AG-002 | required | Use Common Alert Schema for all receivers |
| AG-003 | required | Create metric alerts for critical resource health indicators |
| AG-004 | recommended | Create activity log alerts for subscription-level administrative events |

**AG-001 Prohibitions:**
- Do not create action groups without at least one notification receiver
- Do not hardcode webhook URIs in templates — use Key Vault references or parameters
- Do not use personal email addresses — use distribution lists or shared mailboxes
- Do not disable action groups without documenting the reason

**AG-002 Prohibitions:**
- Do not set useCommonAlertSchema to false — non-standard payloads require custom parsing per alert type

**AG-003 Prohibitions:**
- Do not create alerts without action groups — unnotified alerts are useless
- Do not set severity to 4 (Verbose) for critical metrics — use 0 (Critical) or 1 (Error)

**AG-004 Prohibitions:**
- Do not alert on all activity log events — filter to specific critical operations

### Anti-Patterns

- **Don't**: Do not deploy monitoring without action groups
  **Instead**: Create action groups first, then link them to all alert rules
- **Don't**: Do not use personal email addresses in action groups
  **Instead**: Use distribution lists or team mailboxes for reliable notification delivery

### References

- [Action groups documentation](https://learn.microsoft.com/azure/azure-monitor/alerts/action-groups)
- [Common Alert Schema](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-common-schema)

---

## App Insights

**File**: `app-insights.policy.yaml`
**Services**: application-insights

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| AI-001 | required | Create Application Insights linked to Log Analytics Workspace with workspace-based mode |
| AI-002 | required | Link Application Insights to Log Analytics Workspace via WorkspaceResourceId |
| AI-003 | recommended | Set SamplingPercentage to 100 for POC, reduce for high-traffic production |
| AI-004 | recommended | Output ConnectionString for downstream app configuration |

**AI-001 Prohibitions:**
- NEVER use API version 2024-03-01 — it does not exist for Microsoft.Insights/components
- NEVER create classic (non-workspace-based) Application Insights — always set WorkspaceResourceId
- NEVER include publicNetworkAccessForIngestion or publicNetworkAccessForQuery on Microsoft.Insights/components@2020-02-02 — these properties are NOT supported on this API version
- NEVER use InstrumentationKey for new integrations — use ConnectionString instead

### Anti-Patterns

- **Don't**: Do not create classic Application Insights without WorkspaceResourceId
  **Instead**: Always set WorkspaceResourceId to link to Log Analytics Workspace
- **Don't**: Do not use API version 2024-03-01 for Microsoft.Insights/components
  **Instead**: Use API version 2020-02-02 which is the current stable version
- **Don't**: Do not include publicNetworkAccess properties on Application Insights 2020-02-02
  **Instead**: Control network access via the linked Log Analytics Workspace and Azure Monitor Private Link Scope
- **Don't**: Do not use InstrumentationKey for new integrations
  **Instead**: Use ConnectionString which includes the ingestion endpoint and is forward-compatible

### References

- [Application Insights overview](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [Workspace-based Application Insights](https://learn.microsoft.com/azure/azure-monitor/app/create-workspace-resource)
- [Application Insights sampling](https://learn.microsoft.com/azure/azure-monitor/app/sampling-classic-api)

---

## Log Analytics

**File**: `log-analytics.policy.yaml`
**Services**: log-analytics

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| LA-001 | required | Create Log Analytics Workspace with PerGB2018 SKU and appropriate retention |
| LA-002 | required | Output workspace ID and customer ID for downstream diagnostic settings |
| LA-003 | recommended | Set retention to 30 days for POC, 90 days for production |

**LA-001 Prohibitions:**
- NEVER use Free SKU for production or shared workspaces — use PerGB2018
- NEVER set retentionInDays below 30 for compliance-sensitive workloads
- NEVER set publicNetworkAccessForIngestion to Enabled when private endpoints are available
- NEVER set publicNetworkAccessForQuery to Enabled when private endpoints are available

### Anti-Patterns

- **Don't**: Do not deploy resources without routing diagnostics to Log Analytics
  **Instead**: Create diagnostic settings on every PaaS resource pointing to the shared workspace
- **Don't**: Do not use Free SKU for shared workspaces
  **Instead**: Use PerGB2018 for predictable pricing and full feature set

### References

- [Log Analytics workspace overview](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-workspace-overview)
- [Azure Monitor private link](https://learn.microsoft.com/azure/azure-monitor/logs/private-link-security)
- [Log Analytics pricing](https://learn.microsoft.com/azure/azure-monitor/logs/cost-logs)

---
