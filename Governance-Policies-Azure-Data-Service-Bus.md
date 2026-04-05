# Service Bus
Governance policies for Service Bus

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Premium Service Bus with Entra RBAC and private endpoint | Production Service Bus with local auth disabled, private endpoint, and dead-letter queues |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use SAS keys for Service Bus authentication | Disable local auth and use Entra RBAC with managed identity |
| Do not use Basic or Standard SKU for production | Use Premium SKU for VNet integration, zone redundancy, and message sessions |

### References

- [Service Bus documentation](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-messaging-overview)
- [Service Bus Premium tier](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-premium-messaging)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-SB-001](#AZ-SB-001)</span> | Required | Deploy Service Bus namespace with Premium SKU, TLS 1.2, local auth disabled, and public access off |
| <span style="text-wrap:nowrap;">[AZ-SB-002](#AZ-SB-002)</span> | Required | Create queues and topics with dead-letter and duplicate detection enabled |
| <span style="text-wrap:nowrap;">[AZ-SB-003](#AZ-SB-003)</span> | Required | Create topic subscriptions with dead-letter and appropriate filters |
| <span style="text-wrap:nowrap;">[AZ-SB-004](#AZ-SB-004)</span> | Recommended | Enable diagnostic settings for Service Bus namespace |

<hr />

## AZ-SB-001
Deploy Service Bus namespace with Premium SKU, TLS 1.2, local auth disabled, and public access off

**Severity:** Required  
**Rationale:** Premium SKU provides VNet integration, zone redundancy, and dedicated capacity; local auth bypass RBAC  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ServiceBus/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-servicebus</span> | Private endpoint for Service Bus namespace with groupId 'namespace' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.servicebus.windows.net</span> | Private DNS zone for Service Bus private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Azure Service Bus Data Sender/Receiver</span> | Data Sender (69a216fc) and Data Receiver (4f6d3b9b) RBAC roles for managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-servicebus</span> | Diagnostic settings routing operational and audit logs to Log Analytics |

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

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Service Bus diagnostic logs |

<hr />
