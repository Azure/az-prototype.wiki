# Event Hubs
Governance policies for Event Hubs

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Event Hubs namespace with Entra RBAC and private endpoint</td><td>Standard namespace with local auth disabled, private endpoint, and diagnostics</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use SAS keys for Event Hub authentication</td><td>Disable local auth and use Entra RBAC with managed identity</td></tr>
<tr><td>Do not share consumer groups between applications</td><td>Create a dedicated consumer group per consuming application</td></tr>
</tbody>
</table>

### References

- [Event Hubs documentation](https://learn.microsoft.com/azure/event-hubs/event-hubs-about)
- [Event Hubs security](https://learn.microsoft.com/azure/event-hubs/event-hubs-security-controls)
- [WAF: Event Hubs service guide](https://learn.microsoft.com/azure/well-architected/service-guides/event-hubs)
- [Event Hubs Capture](https://learn.microsoft.com/azure/event-hubs/event-hubs-capture-overview)
- [Event Hubs geo-disaster recovery](https://learn.microsoft.com/azure/event-hubs/event-hubs-geo-dr)

<hr />

### Checks (7)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-EH-001">AZ-EH-001</a></td><td>Required</td><td>Deploy Event Hubs namespace with Standard or Premium SKU, TLS 1.2, and local auth disabled</td></tr>
<tr><td><a href="#AZ-EH-002">AZ-EH-002</a></td><td>Required</td><td>Create Event Hubs with appropriate partition count and message retention</td></tr>
<tr><td><a href="#AZ-EH-003">AZ-EH-003</a></td><td>Required</td><td>Create dedicated consumer groups for each consuming application</td></tr>
<tr><td><a href="#AZ-EH-004">AZ-EH-004</a></td><td>Recommended</td><td>Enable Event Hubs Capture for cold-path analytics</td></tr>
<tr><td><a href="#AZ-EH-005">AZ-EH-005</a></td><td>Recommended</td><td>Enable geo-disaster recovery pairing for critical namespaces</td></tr>
<tr><td><a href="#AZ-EH-006">AZ-EH-006</a></td><td>Recommended</td><td>Use schema registry for event schema management and evolution</td></tr>
<tr><td><a href="#AZ-EH-007">AZ-EH-007</a></td><td>Recommended</td><td>Enable diagnostic settings for Event Hubs namespace</td></tr>
</tbody>
</table>

<hr />

## AZ-EH-001
Deploy Event Hubs namespace with Standard or Premium SKU, TLS 1.2, and local auth disabled

**Severity:** Required  
**Rationale:** Basic SKU lacks consumer groups and capture; local auth bypass Entra RBAC controls  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.EventHub/namespaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-eventhubs</td><td>Private endpoint for Event Hubs namespace with groupId 'namespace'</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.servicebus.windows.net</td><td>Private DNS zone for Event Hubs private endpoint resolution</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Azure Event Hubs Data Sender/Receiver</td><td>RBAC roles granting send and receive permissions on the Event Hubs namespace</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-eventhubs</td><td>Diagnostic settings routing operational and audit logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-EH-002
Create Event Hubs with appropriate partition count and message retention

**Severity:** Required  
**Rationale:** Partition count determines parallelism and cannot be changed after creation; retention affects data availability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.EventHub/namespaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.EventHub/namespaces/eventhubs/consumergroups</td><td>cg-app</td><td>Dedicated consumer group for each consuming application</td></tr>
</tbody>
</table>

<hr />

## AZ-EH-003
Create dedicated consumer groups for each consuming application

**Severity:** Required  
**Rationale:** Shared consumer groups cause checkpoint conflicts and message loss between applications  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventHub/namespaces

<hr />

## AZ-EH-004
Enable Event Hubs Capture for cold-path analytics

**Severity:** Recommended  
**Rationale:** WAF Reliability/Operational Excellence: Capture automatically delivers streaming data to Azure Blob Storage or Data Lake, providing a durable copy of events for replay and analytics  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.EventHub/namespaces

<hr />

## AZ-EH-005
Enable geo-disaster recovery pairing for critical namespaces

**Severity:** Recommended  
**Rationale:** WAF Reliability: Geo-DR creates a metadata-only pairing to a secondary namespace in another region, enabling failover of namespace metadata during regional outages  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.EventHub/namespaces

<hr />

## AZ-EH-006
Use schema registry for event schema management and evolution

**Severity:** Recommended  
**Rationale:** WAF Operational Excellence: Schema registry provides a centralized repository for event schemas, enabling schema validation and versioned evolution across producers and consumers  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventHub/namespaces

<hr />

## AZ-EH-007
Enable diagnostic settings for Event Hubs namespace

**Severity:** Recommended  
**Rationale:** Monitor throughput, errors, and throttled requests for capacity planning  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.EventHub/namespaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Event Hubs diagnostic logs</td></tr>
</tbody>
</table>

<hr />
