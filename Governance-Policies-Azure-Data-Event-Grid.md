# Event Grid
Governance policies for Event Grid

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Event Grid topic with private endpoint and dead-letter | Production Event Grid with Entra auth, private endpoint, and dead-letter storage |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use SAS keys for Event Grid authentication | Disable local auth and use Entra RBAC with managed identity |
| Do not create event subscriptions without dead-letter configuration | Always configure a dead-letter destination for undeliverable events |

### References

- [Event Grid documentation](https://learn.microsoft.com/azure/event-grid/overview)
- [Event Grid security](https://learn.microsoft.com/azure/event-grid/security-authentication)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-EG-001](#AZ-EG-001)</span> | Required | Deploy Event Grid topic with managed identity, TLS 1.2, local auth disabled, and public access off |
| <span style="text-wrap:nowrap;">[AZ-EG-002](#AZ-EG-002)</span> | Required | Configure event subscriptions with dead-letter destination and retry policy |
| <span style="text-wrap:nowrap;">[AZ-EG-003](#AZ-EG-003)</span> | Recommended | Use managed identity for event delivery to Azure destinations |
| <span style="text-wrap:nowrap;">[AZ-EG-004](#AZ-EG-004)</span> | Recommended | Enable diagnostic settings for Event Grid topic |

<hr />

## AZ-EG-001
Deploy Event Grid topic with managed identity, TLS 1.2, local auth disabled, and public access off

**Severity:** Required  
**Rationale:** Managed identity enables secure delivery; disabling local auth prevents SAS key usage  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-eventgrid</span> | Private endpoint for Event Grid topic with groupId 'topic' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.eventgrid.azure.net</span> | Private DNS zone for Event Grid private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.EventGrid/topics/eventSubscriptions</span> | <span style="text-wrap:nowrap;">eg-subscription</span> | Event subscription defining delivery destination and filtering rules |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-eventgrid</span> | Diagnostic settings routing delivery and publish failure logs to Log Analytics |

<hr />

## AZ-EG-002
Configure event subscriptions with dead-letter destination and retry policy

**Severity:** Required  
**Rationale:** Without dead-letter, undeliverable events are lost; retry policy handles transient failures  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">st-deadletter</span> | Storage account hosting the dead-letter blob container for undeliverable events |

<hr />

## AZ-EG-003
Use managed identity for event delivery to Azure destinations

**Severity:** Recommended  
**Rationale:** Managed identity eliminates the need for access keys or connection strings in delivery configuration  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Event Grid Data Sender</span> | Grants Event Grid identity permission to send events to the destination resource |

<hr />

## AZ-EG-004
Enable diagnostic settings for Event Grid topic

**Severity:** Recommended  
**Rationale:** Monitor delivery success rates, failures, and dead-lettered events  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Event Grid diagnostic logs |

<hr />
