# Event Grid
Governance policies for Event Grid

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Event Grid topic with private endpoint and dead-letter</td><td>Production Event Grid with Entra auth, private endpoint, and dead-letter storage</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use SAS keys for Event Grid authentication</td><td>Disable local auth and use Entra RBAC with managed identity</td></tr>
<tr><td>Do not create event subscriptions without dead-letter configuration</td><td>Always configure a dead-letter destination for undeliverable events</td></tr>
</tbody>
</table>

### References

- [Event Grid documentation](https://learn.microsoft.com/azure/event-grid/overview)
- [Event Grid security](https://learn.microsoft.com/azure/event-grid/security-authentication)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-EG-001">AZ-EG-001</a></td><td>Required</td><td>Deploy Event Grid topic with managed identity, TLS 1.2, local auth disabled, and public access off</td></tr>
<tr><td><a href="#AZ-EG-002">AZ-EG-002</a></td><td>Required</td><td>Configure event subscriptions with dead-letter destination and retry policy</td></tr>
<tr><td><a href="#AZ-EG-003">AZ-EG-003</a></td><td>Recommended</td><td>Use managed identity for event delivery to Azure destinations</td></tr>
<tr><td><a href="#AZ-EG-004">AZ-EG-004</a></td><td>Recommended</td><td>Enable diagnostic settings for Event Grid topic</td></tr>
</tbody>
</table>

<hr />

## AZ-EG-001
Deploy Event Grid topic with managed identity, TLS 1.2, local auth disabled, and public access off

**Severity:** Required  
**Rationale:** Managed identity enables secure delivery; disabling local auth prevents SAS key usage  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-eventgrid</td><td>Private endpoint for Event Grid topic with groupId 'topic'</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.eventgrid.azure.net</td><td>Private DNS zone for Event Grid private endpoint resolution</td></tr>
<tr><td>Microsoft.EventGrid/topics/eventSubscriptions</td><td>eg-subscription</td><td>Event subscription defining delivery destination and filtering rules</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-eventgrid</td><td>Diagnostic settings routing delivery and publish failure logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-EG-002
Configure event subscriptions with dead-letter destination and retry policy

**Severity:** Required  
**Rationale:** Without dead-letter, undeliverable events are lost; retry policy handles transient failures  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Storage/storageAccounts</td><td>st-deadletter</td><td>Storage account hosting the dead-letter blob container for undeliverable events</td></tr>
</tbody>
</table>

<hr />

## AZ-EG-003
Use managed identity for event delivery to Azure destinations

**Severity:** Recommended  
**Rationale:** Managed identity eliminates the need for access keys or connection strings in delivery configuration  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Event Grid Data Sender</td><td>Grants Event Grid identity permission to send events to the destination resource</td></tr>
</tbody>
</table>

<hr />

## AZ-EG-004
Enable diagnostic settings for Event Grid topic

**Severity:** Recommended  
**Rationale:** Monitor delivery success rates, failures, and dead-lettered events  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Event Grid diagnostic logs</td></tr>
</tbody>
</table>

<hr />
