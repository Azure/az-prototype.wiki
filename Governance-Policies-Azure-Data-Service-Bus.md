# Service Bus
Governance policies for Service Bus

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Premium Service Bus with Entra RBAC and private endpoint</td><td>Production Service Bus with local auth disabled, private endpoint, and dead-letter queues</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use SAS keys for Service Bus authentication</td><td>Disable local auth and use Entra RBAC with managed identity</td></tr>
<tr><td>Do not use Basic or Standard SKU for production</td><td>Use Premium SKU for VNet integration, zone redundancy, and message sessions</td></tr>
</tbody>
</table>

### References

- [Service Bus documentation](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-messaging-overview)
- [Service Bus Premium tier](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-premium-messaging)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-SB-001">AZ-SB-001</a></td><td>Required</td><td>Deploy Service Bus namespace with Premium SKU, TLS 1.2, local auth disabled, and public access off</td></tr>
<tr><td><a href="#AZ-SB-002">AZ-SB-002</a></td><td>Required</td><td>Create queues and topics with dead-letter and duplicate detection enabled</td></tr>
<tr><td><a href="#AZ-SB-003">AZ-SB-003</a></td><td>Required</td><td>Create topic subscriptions with dead-letter and appropriate filters</td></tr>
<tr><td><a href="#AZ-SB-004">AZ-SB-004</a></td><td>Recommended</td><td>Enable diagnostic settings for Service Bus namespace</td></tr>
</tbody>
</table>

<hr />

## AZ-SB-001
Deploy Service Bus namespace with Premium SKU, TLS 1.2, local auth disabled, and public access off

**Severity:** Required  
**Rationale:** Premium SKU provides VNet integration, zone redundancy, and dedicated capacity; local auth bypass RBAC  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ServiceBus/namespaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-servicebus</td><td>Private endpoint for Service Bus namespace with groupId 'namespace'</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.servicebus.windows.net</td><td>Private DNS zone for Service Bus private endpoint resolution</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Azure Service Bus Data Sender/Receiver</td><td>Data Sender (69a216fc) and Data Receiver (4f6d3b9b) RBAC roles for managed identity</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-servicebus</td><td>Diagnostic settings routing operational and audit logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-SB-002
Create queues and topics with dead-letter and duplicate detection enabled

**Severity:** Required  
**Rationale:** Dead-letter queues capture failed messages for investigation; duplicate detection prevents reprocessing  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ServiceBus/namespaces

<hr />

## AZ-SB-003
Create topic subscriptions with dead-letter and appropriate filters

**Severity:** Required  
**Rationale:** Subscriptions without filters receive all messages; dead-letter captures failures  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ServiceBus/namespaces

<hr />

## AZ-SB-004
Enable diagnostic settings for Service Bus namespace

**Severity:** Recommended  
**Rationale:** Monitor message counts, throttled requests, and dead-letter queue depth  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.ServiceBus/namespaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Service Bus diagnostic logs</td></tr>
</tbody>
</table>

<hr />
