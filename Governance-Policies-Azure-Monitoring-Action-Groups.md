# Action Groups
Governance policies for Action Groups

**Domain:** `azure-monitoring`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Action group with multi-channel notifications and metric alerts</td><td>Action group with email, webhook, and role-based receivers linked to metric alerts</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy monitoring without action groups</td><td>Create action groups first, then link them to all alert rules</td></tr>
<tr><td>Do not use personal email addresses in action groups</td><td>Use distribution lists or team mailboxes for reliable notification delivery</td></tr>
</tbody>
</table>

### References

- [Action groups documentation](https://learn.microsoft.com/azure/azure-monitor/alerts/action-groups)
- [Common Alert Schema](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-common-schema)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-AG-001">AZ-AG-001</a></td><td>Required</td><td>Create action groups with email and webhook notification channels for critical alerts</td></tr>
<tr><td><a href="#AZ-AG-002">AZ-AG-002</a></td><td>Required</td><td>Use Common Alert Schema for all receivers</td></tr>
<tr><td><a href="#AZ-AG-003">AZ-AG-003</a></td><td>Required</td><td>Create metric alerts for critical resource health indicators</td></tr>
<tr><td><a href="#AZ-AG-004">AZ-AG-004</a></td><td>Recommended</td><td>Create activity log alerts for subscription-level administrative events</td></tr>
</tbody>
</table>

<hr />

## AZ-AG-001
Create action groups with email and webhook notification channels for critical alerts

**Severity:** Required  
**Rationale:** Without action groups, alerts fire but nobody is notified — incidents go undetected  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/actionGroups

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/metricAlerts</td><td>alert-critical-metrics</td><td>Metric alert rules that reference this action group for notification delivery</td></tr>
<tr><td>Microsoft.Insights/scheduledQueryRules</td><td>alert-log-query</td><td>Log alert rules based on KQL queries that reference this action group</td></tr>
<tr><td>Microsoft.Insights/activityLogAlerts</td><td>alert-activity-log</td><td>Activity log alerts for subscription-level administrative events</td></tr>
</tbody>
</table>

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

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/actionGroups</td><td>ag-ops</td><td>Action group defining notification receivers for metric alert delivery</td></tr>
</tbody>
</table>

<hr />

## AZ-AG-004
Create activity log alerts for subscription-level administrative events

**Severity:** Recommended  
**Rationale:** Track resource deletions, role assignments, and policy changes at the subscription level  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Insights/actionGroups

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/actionGroups</td><td>ag-ops</td><td>Action group defining notification receivers for activity log alert delivery</td></tr>
</tbody>
</table>

<hr />
