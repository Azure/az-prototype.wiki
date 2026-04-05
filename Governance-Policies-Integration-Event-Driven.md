# Event Driven
Governance policies for Event Driven

**Domain:** `integration`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Event Grid to Function App with dead-letter</td><td>System topic subscription delivering to Azure Function with managed identity and dead-letter storage</td></tr>
<tr><td>Service Bus trigger with managed identity</td><td>Function App consuming Service Bus queue using managed identity connection string-free binding</td></tr>
<tr><td>Event Hub to Stream Analytics pipeline</td><td>Real-time stream processing with Event Hub input, Stream Analytics windowed query, and blob output</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use connection strings for event source authentication</td><td>Use managed identity with RBAC role assignments for all event source connections</td></tr>
<tr><td>Do not skip dead-letter configuration on any event subscription or queue</td><td>Always configure dead-letter storage for Event Grid and ensure deadLetteringOnMessageExpiration for Service Bus</td></tr>
<tr><td>Do not process events without idempotency checks</td><td>Use message deduplication (requiresDuplicateDetection) and implement idempotent event handlers</td></tr>
</tbody>
</table>

### References

- [Event Grid dead-letter and retry](https://learn.microsoft.com/azure/event-grid/delivery-and-retry)
- [Service Bus dead-letter queues](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-dead-letter-queues)
- [Azure Functions Service Bus trigger](https://learn.microsoft.com/azure/azure-functions/functions-bindings-service-bus-trigger)
- [Stream Analytics with Event Hubs](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-define-inputs)
- [Event Grid managed identity delivery](https://learn.microsoft.com/azure/event-grid/managed-service-identity)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#CC-INT-ED-001">CC-INT-ED-001</a></td><td>Required</td><td>Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery</td></tr>
<tr><td><a href="#CC-INT-ED-002">CC-INT-ED-002</a></td><td>Required</td><td>Wire Service Bus triggers to Function App or Container App using managed identity connections</td></tr>
<tr><td><a href="#CC-INT-ED-003">CC-INT-ED-003</a></td><td>Required</td><td>Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines</td></tr>
<tr><td><a href="#CC-INT-ED-004">CC-INT-ED-004</a></td><td>Required</td><td>Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid</td></tr>
<tr><td><a href="#CC-INT-ED-005">CC-INT-ED-005</a></td><td>Required</td><td>Implement poison message handling patterns for failed message processing</td></tr>
</tbody>
</table>

<hr />

## CC-INT-ED-001
Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery

**Severity:** Required  
**Rationale:** Event Grid provides at-least-once delivery; dead-letter captures undeliverable events; managed identity eliminates connection strings  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventGrid/topics
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.StreamAnalytics/streamingjobs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.EventGrid/systemTopics</td><td>system-topic</td><td>System topic with managed identity for secure event delivery</td></tr>
<tr><td>Microsoft.Storage/storageAccounts</td><td>dead-letter-storage</td><td>Storage account with blob container for dead-letter event capture</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>eg-dlq-role</td><td>Storage Blob Data Contributor role for Event Grid to write dead-letter blobs</td></tr>
</tbody>
</table>

<hr />

## CC-INT-ED-002
Wire Service Bus triggers to Function App or Container App using managed identity connections

**Severity:** Required  
**Rationale:** Service Bus provides reliable ordered messaging; managed identity eliminates connection string management and rotation burden  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventGrid/topics
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.StreamAnalytics/streamingjobs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>fn-sb-data-receiver</td><td>Azure Service Bus Data Receiver role (4f6d3b9b-027b-4f4c-9142-0e5a2a2247e0) for Function App identity</td></tr>
</tbody>
</table>

<hr />

## CC-INT-ED-003
Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines

**Severity:** Required  
**Rationale:** Event Hubs provides high-throughput ingestion; Stream Analytics handles windowed aggregation; output to durable storage completes the pipeline  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventGrid/topics
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.StreamAnalytics/streamingjobs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.EventHub/namespaces/eventhubs/consumergroups</td><td>asa-consumer-group</td><td>Dedicated consumer group for Stream Analytics — never use $Default</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>asa-eh-receiver</td><td>Azure Event Hubs Data Receiver role for Stream Analytics managed identity</td></tr>
</tbody>
</table>

<hr />

## CC-INT-ED-004
Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid

**Severity:** Required  
**Rationale:** Dead-letter captures messages/events that cannot be delivered or processed, enabling investigation and replay  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventGrid/topics
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.StreamAnalytics/streamingjobs

<hr />

## CC-INT-ED-005
Implement poison message handling patterns for failed message processing

**Severity:** Required  
**Rationale:** Poison messages that repeatedly fail processing block other messages; explicit handling prevents queue stalls  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.EventGrid/topics
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.StreamAnalytics/streamingjobs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/metricAlerts</td><td>dlq-depth-alert</td><td>Alert when dead-letter queue depth exceeds threshold — triggers investigation</td></tr>
<tr><td>Microsoft.Insights/actionGroups</td><td>ops-action-group</td><td>Action group for dead-letter alerts — email and webhook notifications</td></tr>
</tbody>
</table>

<hr />
