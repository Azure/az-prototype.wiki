# Event Driven
Governance policies for Event Driven

**Domain:** `integration`

### Patterns

| Name | Description |
| ---- | ----------- |
| Event Grid to Function App with dead-letter | System topic subscription delivering to Azure Function with managed identity and dead-letter storage |
| Service Bus trigger with managed identity | Function App consuming Service Bus queue using managed identity connection string-free binding |
| Event Hub to Stream Analytics pipeline | Real-time stream processing with Event Hub input, Stream Analytics windowed query, and blob output |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use connection strings for event source authentication | Use managed identity with RBAC role assignments for all event source connections |
| Do not skip dead-letter configuration on any event subscription or queue | Always configure dead-letter storage for Event Grid and ensure deadLetteringOnMessageExpiration for Service Bus |
| Do not process events without idempotency checks | Use message deduplication (requiresDuplicateDetection) and implement idempotent event handlers |

### References

- [Event Grid dead-letter and retry](https://learn.microsoft.com/azure/event-grid/delivery-and-retry)
- [Service Bus dead-letter queues](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-dead-letter-queues)
- [Azure Functions Service Bus trigger](https://learn.microsoft.com/azure/azure-functions/functions-bindings-service-bus-trigger)
- [Stream Analytics with Event Hubs](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-define-inputs)
- [Event Grid managed identity delivery](https://learn.microsoft.com/azure/event-grid/managed-service-identity)

<hr />

### Checks (30)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[CC-INT-ED-001](#CC-INT-ED-001)</span> | Required | Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery |
| <span style="text-wrap:nowrap;">[CC-INT-ED-001](#CC-INT-ED-001)</span> | Required | Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery |
| <span style="text-wrap:nowrap;">[CC-INT-ED-001](#CC-INT-ED-001)</span> | Required | Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery |
| <span style="text-wrap:nowrap;">[CC-INT-ED-001](#CC-INT-ED-001)</span> | Required | Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery |
| <span style="text-wrap:nowrap;">[CC-INT-ED-001](#CC-INT-ED-001)</span> | Required | Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery |
| <span style="text-wrap:nowrap;">[CC-INT-ED-001](#CC-INT-ED-001)</span> | Required | Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery |
| <span style="text-wrap:nowrap;">[CC-INT-ED-002](#CC-INT-ED-002)</span> | Required | Wire Service Bus triggers to Function App or Container App using managed identity connections |
| <span style="text-wrap:nowrap;">[CC-INT-ED-002](#CC-INT-ED-002)</span> | Required | Wire Service Bus triggers to Function App or Container App using managed identity connections |
| <span style="text-wrap:nowrap;">[CC-INT-ED-002](#CC-INT-ED-002)</span> | Required | Wire Service Bus triggers to Function App or Container App using managed identity connections |
| <span style="text-wrap:nowrap;">[CC-INT-ED-002](#CC-INT-ED-002)</span> | Required | Wire Service Bus triggers to Function App or Container App using managed identity connections |
| <span style="text-wrap:nowrap;">[CC-INT-ED-002](#CC-INT-ED-002)</span> | Required | Wire Service Bus triggers to Function App or Container App using managed identity connections |
| <span style="text-wrap:nowrap;">[CC-INT-ED-002](#CC-INT-ED-002)</span> | Required | Wire Service Bus triggers to Function App or Container App using managed identity connections |
| <span style="text-wrap:nowrap;">[CC-INT-ED-003](#CC-INT-ED-003)</span> | Required | Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines |
| <span style="text-wrap:nowrap;">[CC-INT-ED-003](#CC-INT-ED-003)</span> | Required | Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines |
| <span style="text-wrap:nowrap;">[CC-INT-ED-003](#CC-INT-ED-003)</span> | Required | Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines |
| <span style="text-wrap:nowrap;">[CC-INT-ED-003](#CC-INT-ED-003)</span> | Required | Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines |
| <span style="text-wrap:nowrap;">[CC-INT-ED-003](#CC-INT-ED-003)</span> | Required | Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines |
| <span style="text-wrap:nowrap;">[CC-INT-ED-003](#CC-INT-ED-003)</span> | Required | Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines |
| <span style="text-wrap:nowrap;">[CC-INT-ED-004](#CC-INT-ED-004)</span> | Required | Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid |
| <span style="text-wrap:nowrap;">[CC-INT-ED-004](#CC-INT-ED-004)</span> | Required | Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid |
| <span style="text-wrap:nowrap;">[CC-INT-ED-004](#CC-INT-ED-004)</span> | Required | Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid |
| <span style="text-wrap:nowrap;">[CC-INT-ED-004](#CC-INT-ED-004)</span> | Required | Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid |
| <span style="text-wrap:nowrap;">[CC-INT-ED-004](#CC-INT-ED-004)</span> | Required | Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid |
| <span style="text-wrap:nowrap;">[CC-INT-ED-004](#CC-INT-ED-004)</span> | Required | Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid |
| <span style="text-wrap:nowrap;">[CC-INT-ED-005](#CC-INT-ED-005)</span> | Required | Implement poison message handling patterns for failed message processing |
| <span style="text-wrap:nowrap;">[CC-INT-ED-005](#CC-INT-ED-005)</span> | Required | Implement poison message handling patterns for failed message processing |
| <span style="text-wrap:nowrap;">[CC-INT-ED-005](#CC-INT-ED-005)</span> | Required | Implement poison message handling patterns for failed message processing |
| <span style="text-wrap:nowrap;">[CC-INT-ED-005](#CC-INT-ED-005)</span> | Required | Implement poison message handling patterns for failed message processing |
| <span style="text-wrap:nowrap;">[CC-INT-ED-005](#CC-INT-ED-005)</span> | Required | Implement poison message handling patterns for failed message processing |
| <span style="text-wrap:nowrap;">[CC-INT-ED-005](#CC-INT-ED-005)</span> | Required | Implement poison message handling patterns for failed message processing |

<hr />

## CC-INT-ED-001
Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery

**Severity:** Required  
**Rationale:** Event Grid provides at-least-once delivery; dead-letter captures undeliverable events; managed identity eliminates connection strings  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventGrid/systemTopics</span> | <span style="text-wrap:nowrap;">system-topic</span> | System topic with managed identity for secure event delivery |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">dead-letter-storage</span> | Storage account with blob container for dead-letter event capture |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">eg-dlq-role</span> | Storage Blob Data Contributor role for Event Grid to write dead-letter blobs |

<hr />

## CC-INT-ED-001
Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery

**Severity:** Required  
**Rationale:** Event Grid provides at-least-once delivery; dead-letter captures undeliverable events; managed identity eliminates connection strings  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ServiceBus/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventGrid/systemTopics</span> | <span style="text-wrap:nowrap;">system-topic</span> | System topic with managed identity for secure event delivery |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">dead-letter-storage</span> | Storage account with blob container for dead-letter event capture |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">eg-dlq-role</span> | Storage Blob Data Contributor role for Event Grid to write dead-letter blobs |

<hr />

## CC-INT-ED-001
Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery

**Severity:** Required  
**Rationale:** Event Grid provides at-least-once delivery; dead-letter captures undeliverable events; managed identity eliminates connection strings  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventHub/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventGrid/systemTopics</span> | <span style="text-wrap:nowrap;">system-topic</span> | System topic with managed identity for secure event delivery |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">dead-letter-storage</span> | Storage account with blob container for dead-letter event capture |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">eg-dlq-role</span> | Storage Blob Data Contributor role for Event Grid to write dead-letter blobs |

<hr />

## CC-INT-ED-001
Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery

**Severity:** Required  
**Rationale:** Event Grid provides at-least-once delivery; dead-letter captures undeliverable events; managed identity eliminates connection strings  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventGrid/systemTopics</span> | <span style="text-wrap:nowrap;">system-topic</span> | System topic with managed identity for secure event delivery |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">dead-letter-storage</span> | Storage account with blob container for dead-letter event capture |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">eg-dlq-role</span> | Storage Blob Data Contributor role for Event Grid to write dead-letter blobs |

<hr />

## CC-INT-ED-001
Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery

**Severity:** Required  
**Rationale:** Event Grid provides at-least-once delivery; dead-letter captures undeliverable events; managed identity eliminates connection strings  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventGrid/systemTopics</span> | <span style="text-wrap:nowrap;">system-topic</span> | System topic with managed identity for secure event delivery |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">dead-letter-storage</span> | Storage account with blob container for dead-letter event capture |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">eg-dlq-role</span> | Storage Blob Data Contributor role for Event Grid to write dead-letter blobs |

<hr />

## CC-INT-ED-001
Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery

**Severity:** Required  
**Rationale:** Event Grid provides at-least-once delivery; dead-letter captures undeliverable events; managed identity eliminates connection strings  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.StreamAnalytics/streamingjobs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventGrid/systemTopics</span> | <span style="text-wrap:nowrap;">system-topic</span> | System topic with managed identity for secure event delivery |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">dead-letter-storage</span> | Storage account with blob container for dead-letter event capture |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">eg-dlq-role</span> | Storage Blob Data Contributor role for Event Grid to write dead-letter blobs |

<hr />

## CC-INT-ED-002
Wire Service Bus triggers to Function App or Container App using managed identity connections

**Severity:** Required  
**Rationale:** Service Bus provides reliable ordered messaging; managed identity eliminates connection string management and rotation burden  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-receiver</span> | Azure Service Bus Data Receiver role (4f6d3b9b-027b-4f4c-9142-0e5a2a2247e0) for Function App identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-sender</span> | Azure Service Bus Data Sender role (69a216fc-b8fb-44d8-bc22-1f3c2cd27a39) if Function App also sends messages |

<hr />

## CC-INT-ED-002
Wire Service Bus triggers to Function App or Container App using managed identity connections

**Severity:** Required  
**Rationale:** Service Bus provides reliable ordered messaging; managed identity eliminates connection string management and rotation burden  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ServiceBus/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-receiver</span> | Azure Service Bus Data Receiver role (4f6d3b9b-027b-4f4c-9142-0e5a2a2247e0) for Function App identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-sender</span> | Azure Service Bus Data Sender role (69a216fc-b8fb-44d8-bc22-1f3c2cd27a39) if Function App also sends messages |

<hr />

## CC-INT-ED-002
Wire Service Bus triggers to Function App or Container App using managed identity connections

**Severity:** Required  
**Rationale:** Service Bus provides reliable ordered messaging; managed identity eliminates connection string management and rotation burden  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventHub/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-receiver</span> | Azure Service Bus Data Receiver role (4f6d3b9b-027b-4f4c-9142-0e5a2a2247e0) for Function App identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-sender</span> | Azure Service Bus Data Sender role (69a216fc-b8fb-44d8-bc22-1f3c2cd27a39) if Function App also sends messages |

<hr />

## CC-INT-ED-002
Wire Service Bus triggers to Function App or Container App using managed identity connections

**Severity:** Required  
**Rationale:** Service Bus provides reliable ordered messaging; managed identity eliminates connection string management and rotation burden  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-receiver</span> | Azure Service Bus Data Receiver role (4f6d3b9b-027b-4f4c-9142-0e5a2a2247e0) for Function App identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-sender</span> | Azure Service Bus Data Sender role (69a216fc-b8fb-44d8-bc22-1f3c2cd27a39) if Function App also sends messages |

<hr />

## CC-INT-ED-002
Wire Service Bus triggers to Function App or Container App using managed identity connections

**Severity:** Required  
**Rationale:** Service Bus provides reliable ordered messaging; managed identity eliminates connection string management and rotation burden  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-receiver</span> | Azure Service Bus Data Receiver role (4f6d3b9b-027b-4f4c-9142-0e5a2a2247e0) for Function App identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-sender</span> | Azure Service Bus Data Sender role (69a216fc-b8fb-44d8-bc22-1f3c2cd27a39) if Function App also sends messages |

<hr />

## CC-INT-ED-002
Wire Service Bus triggers to Function App or Container App using managed identity connections

**Severity:** Required  
**Rationale:** Service Bus provides reliable ordered messaging; managed identity eliminates connection string management and rotation burden  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.StreamAnalytics/streamingjobs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-receiver</span> | Azure Service Bus Data Receiver role (4f6d3b9b-027b-4f4c-9142-0e5a2a2247e0) for Function App identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">fn-sb-data-sender</span> | Azure Service Bus Data Sender role (69a216fc-b8fb-44d8-bc22-1f3c2cd27a39) if Function App also sends messages |

<hr />

## CC-INT-ED-003
Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines

**Severity:** Required  
**Rationale:** Event Hubs provides high-throughput ingestion; Stream Analytics handles windowed aggregation; output to durable storage completes the pipeline  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventHub/namespaces/eventhubs/consumergroups</span> | <span style="text-wrap:nowrap;">asa-consumer-group</span> | Dedicated consumer group for Stream Analytics — never use $Default |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-eh-receiver</span> | Azure Event Hubs Data Receiver role for Stream Analytics managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-storage-contributor</span> | Storage Blob Data Contributor role for Stream Analytics output |

<hr />

## CC-INT-ED-003
Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines

**Severity:** Required  
**Rationale:** Event Hubs provides high-throughput ingestion; Stream Analytics handles windowed aggregation; output to durable storage completes the pipeline  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ServiceBus/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventHub/namespaces/eventhubs/consumergroups</span> | <span style="text-wrap:nowrap;">asa-consumer-group</span> | Dedicated consumer group for Stream Analytics — never use $Default |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-eh-receiver</span> | Azure Event Hubs Data Receiver role for Stream Analytics managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-storage-contributor</span> | Storage Blob Data Contributor role for Stream Analytics output |

<hr />

## CC-INT-ED-003
Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines

**Severity:** Required  
**Rationale:** Event Hubs provides high-throughput ingestion; Stream Analytics handles windowed aggregation; output to durable storage completes the pipeline  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventHub/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventHub/namespaces/eventhubs/consumergroups</span> | <span style="text-wrap:nowrap;">asa-consumer-group</span> | Dedicated consumer group for Stream Analytics — never use $Default |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-eh-receiver</span> | Azure Event Hubs Data Receiver role for Stream Analytics managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-storage-contributor</span> | Storage Blob Data Contributor role for Stream Analytics output |

<hr />

## CC-INT-ED-003
Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines

**Severity:** Required  
**Rationale:** Event Hubs provides high-throughput ingestion; Stream Analytics handles windowed aggregation; output to durable storage completes the pipeline  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventHub/namespaces/eventhubs/consumergroups</span> | <span style="text-wrap:nowrap;">asa-consumer-group</span> | Dedicated consumer group for Stream Analytics — never use $Default |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-eh-receiver</span> | Azure Event Hubs Data Receiver role for Stream Analytics managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-storage-contributor</span> | Storage Blob Data Contributor role for Stream Analytics output |

<hr />

## CC-INT-ED-003
Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines

**Severity:** Required  
**Rationale:** Event Hubs provides high-throughput ingestion; Stream Analytics handles windowed aggregation; output to durable storage completes the pipeline  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventHub/namespaces/eventhubs/consumergroups</span> | <span style="text-wrap:nowrap;">asa-consumer-group</span> | Dedicated consumer group for Stream Analytics — never use $Default |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-eh-receiver</span> | Azure Event Hubs Data Receiver role for Stream Analytics managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-storage-contributor</span> | Storage Blob Data Contributor role for Stream Analytics output |

<hr />

## CC-INT-ED-003
Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines

**Severity:** Required  
**Rationale:** Event Hubs provides high-throughput ingestion; Stream Analytics handles windowed aggregation; output to durable storage completes the pipeline  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.StreamAnalytics/streamingjobs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventHub/namespaces/eventhubs/consumergroups</span> | <span style="text-wrap:nowrap;">asa-consumer-group</span> | Dedicated consumer group for Stream Analytics — never use $Default |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-eh-receiver</span> | Azure Event Hubs Data Receiver role for Stream Analytics managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">asa-storage-contributor</span> | Storage Blob Data Contributor role for Stream Analytics output |

<hr />

## CC-INT-ED-004
Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid

**Severity:** Required  
**Rationale:** Dead-letter captures messages/events that cannot be delivered or processed, enabling investigation and replay  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventGrid/topics

<hr />

## CC-INT-ED-004
Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid

**Severity:** Required  
**Rationale:** Dead-letter captures messages/events that cannot be delivered or processed, enabling investigation and replay  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ServiceBus/namespaces

<hr />

## CC-INT-ED-004
Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid

**Severity:** Required  
**Rationale:** Dead-letter captures messages/events that cannot be delivered or processed, enabling investigation and replay  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.EventHub/namespaces

<hr />

## CC-INT-ED-004
Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid

**Severity:** Required  
**Rationale:** Dead-letter captures messages/events that cannot be delivered or processed, enabling investigation and replay  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## CC-INT-ED-004
Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid

**Severity:** Required  
**Rationale:** Dead-letter captures messages/events that cannot be delivered or processed, enabling investigation and replay  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

<hr />

## CC-INT-ED-004
Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid

**Severity:** Required  
**Rationale:** Dead-letter captures messages/events that cannot be delivered or processed, enabling investigation and replay  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.StreamAnalytics/streamingjobs

<hr />

## CC-INT-ED-005
Implement poison message handling patterns for failed message processing

**Severity:** Required  
**Rationale:** Poison messages that repeatedly fail processing block other messages; explicit handling prevents queue stalls  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.EventGrid/topics

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/metricAlerts</span> | <span style="text-wrap:nowrap;">dlq-depth-alert</span> | Alert when dead-letter queue depth exceeds threshold — triggers investigation |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ops-action-group</span> | Action group for dead-letter alerts — email and webhook notifications |

<hr />

## CC-INT-ED-005
Implement poison message handling patterns for failed message processing

**Severity:** Required  
**Rationale:** Poison messages that repeatedly fail processing block other messages; explicit handling prevents queue stalls  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.ServiceBus/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/metricAlerts</span> | <span style="text-wrap:nowrap;">dlq-depth-alert</span> | Alert when dead-letter queue depth exceeds threshold — triggers investigation |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ops-action-group</span> | Action group for dead-letter alerts — email and webhook notifications |

<hr />

## CC-INT-ED-005
Implement poison message handling patterns for failed message processing

**Severity:** Required  
**Rationale:** Poison messages that repeatedly fail processing block other messages; explicit handling prevents queue stalls  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.EventHub/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/metricAlerts</span> | <span style="text-wrap:nowrap;">dlq-depth-alert</span> | Alert when dead-letter queue depth exceeds threshold — triggers investigation |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ops-action-group</span> | Action group for dead-letter alerts — email and webhook notifications |

<hr />

## CC-INT-ED-005
Implement poison message handling patterns for failed message processing

**Severity:** Required  
**Rationale:** Poison messages that repeatedly fail processing block other messages; explicit handling prevents queue stalls  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/metricAlerts</span> | <span style="text-wrap:nowrap;">dlq-depth-alert</span> | Alert when dead-letter queue depth exceeds threshold — triggers investigation |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ops-action-group</span> | Action group for dead-letter alerts — email and webhook notifications |

<hr />

## CC-INT-ED-005
Implement poison message handling patterns for failed message processing

**Severity:** Required  
**Rationale:** Poison messages that repeatedly fail processing block other messages; explicit handling prevents queue stalls  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/metricAlerts</span> | <span style="text-wrap:nowrap;">dlq-depth-alert</span> | Alert when dead-letter queue depth exceeds threshold — triggers investigation |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ops-action-group</span> | Action group for dead-letter alerts — email and webhook notifications |

<hr />

## CC-INT-ED-005
Implement poison message handling patterns for failed message processing

**Severity:** Required  
**Rationale:** Poison messages that repeatedly fail processing block other messages; explicit handling prevents queue stalls  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.StreamAnalytics/streamingjobs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/metricAlerts</span> | <span style="text-wrap:nowrap;">dlq-depth-alert</span> | Alert when dead-letter queue depth exceeds threshold — triggers investigation |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ops-action-group</span> | Action group for dead-letter alerts — email and webhook notifications |

<hr />
