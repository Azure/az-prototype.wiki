# Action Groups
Governance policies for Action Groups

**Domain:** `azure-monitoring`

### Patterns

| Name | Description |
| ---- | ----------- |
| Action group with multi-channel notifications and metric alerts | Action group with email, webhook, and role-based receivers linked to metric alerts |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy monitoring without action groups | Create action groups first, then link them to all alert rules |
| Do not use personal email addresses in action groups | Use distribution lists or team mailboxes for reliable notification delivery |

### References

- [Action groups documentation](https://learn.microsoft.com/azure/azure-monitor/alerts/action-groups)
- [Common Alert Schema](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-common-schema)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-AG-001](#AZ-AG-001)</span> | Required | Create action groups with email and webhook notification channels for critical alerts |
| <span style="text-wrap:nowrap;">[AZ-AG-002](#AZ-AG-002)</span> | Required | Use Common Alert Schema for all receivers |
| <span style="text-wrap:nowrap;">[AZ-AG-003](#AZ-AG-003)</span> | Required | Create metric alerts for critical resource health indicators |
| <span style="text-wrap:nowrap;">[AZ-AG-004](#AZ-AG-004)</span> | Recommended | Create activity log alerts for subscription-level administrative events |

<hr />

## AZ-AG-001
Create action groups with email and webhook notification channels for critical alerts

**Severity:** Required  
**Rationale:** Without action groups, alerts fire but nobody is notified — incidents go undetected  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/actionGroups

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/metricAlerts</span> | <span style="text-wrap:nowrap;">alert-critical-metrics</span> | Metric alert rules that reference this action group for notification delivery |
| <span style="text-wrap:nowrap;">Microsoft.Insights/scheduledQueryRules</span> | <span style="text-wrap:nowrap;">alert-log-query</span> | Log alert rules based on KQL queries that reference this action group |
| <span style="text-wrap:nowrap;">Microsoft.Insights/activityLogAlerts</span> | <span style="text-wrap:nowrap;">alert-activity-log</span> | Activity log alerts for subscription-level administrative events |

<hr />

## AZ-AG-002
Use Common Alert Schema for all receivers

**Severity:** Required  
**Rationale:** Common Alert Schema provides a standardized payload format across all alert types for consistent processing  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/actionGroups

<hr />

## AZ-AG-003
Create metric alerts for critical resource health indicators

**Severity:** Required  
**Rationale:** Proactive alerting on CPU, memory, response time, and error rate prevents outages from going undetected  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/actionGroups

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group defining notification receivers for metric alert delivery |

<hr />

## AZ-AG-004
Create activity log alerts for subscription-level administrative events

**Severity:** Recommended  
**Rationale:** Track resource deletions, role assignments, and policy changes at the subscription level  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/actionGroups

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group defining notification receivers for activity log alert delivery |

<hr />
