# Event Hubs
Governance policies for Event Hubs

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Event Hubs namespace with Entra RBAC and private endpoint | Standard namespace with local auth disabled, private endpoint, and diagnostics |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use SAS keys for Event Hub authentication | Disable local auth and use Entra RBAC with managed identity |
| Do not share consumer groups between applications | Create a dedicated consumer group per consuming application |

### References

- [Event Hubs documentation](https://learn.microsoft.com/azure/event-hubs/event-hubs-about)
- [Event Hubs security](https://learn.microsoft.com/azure/event-hubs/event-hubs-security-controls)
- [WAF: Event Hubs service guide](https://learn.microsoft.com/azure/well-architected/service-guides/event-hubs)
- [Event Hubs Capture](https://learn.microsoft.com/azure/event-hubs/event-hubs-capture-overview)
- [Event Hubs geo-disaster recovery](https://learn.microsoft.com/azure/event-hubs/event-hubs-geo-dr)

<hr />

### Checks (7)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-EH-001](#AZ-EH-001)</span> | Required | Deploy Event Hubs namespace with Standard or Premium SKU, TLS 1.2, and local auth disabled |
| <span style="text-wrap:nowrap;">[AZ-EH-002](#AZ-EH-002)</span> | Required | Create Event Hubs with appropriate partition count and message retention |
| <span style="text-wrap:nowrap;">[AZ-EH-003](#AZ-EH-003)</span> | Required | Create dedicated consumer groups for each consuming application |
| <span style="text-wrap:nowrap;">[AZ-EH-004](#AZ-EH-004)</span> | Recommended | Enable Event Hubs Capture for cold-path analytics |
| <span style="text-wrap:nowrap;">[AZ-EH-005](#AZ-EH-005)</span> | Recommended | Enable geo-disaster recovery pairing for critical namespaces |
| <span style="text-wrap:nowrap;">[AZ-EH-006](#AZ-EH-006)</span> | Recommended | Use schema registry for event schema management and evolution |
| <span style="text-wrap:nowrap;">[AZ-EH-007](#AZ-EH-007)</span> | Recommended | Enable diagnostic settings for Event Hubs namespace |

<hr />

## AZ-EH-001
Deploy Event Hubs namespace with Standard or Premium SKU, TLS 1.2, and local auth disabled

**Severity:** Required  
**Rationale:** Basic SKU lacks consumer groups and capture; local auth bypass Entra RBAC controls  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.EventHub/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-eventhubs</span> | Private endpoint for Event Hubs namespace with groupId 'namespace' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.servicebus.windows.net</span> | Private DNS zone for Event Hubs private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Azure Event Hubs Data Sender/Receiver</span> | RBAC roles granting send and receive permissions on the Event Hubs namespace |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-eventhubs</span> | Diagnostic settings routing operational and audit logs to Log Analytics |

<hr />

## AZ-EH-002
Create Event Hubs with appropriate partition count and message retention

**Severity:** Required  
**Rationale:** Partition count determines parallelism and cannot be changed after creation; retention affects data availability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.EventHub/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.EventHub/namespaces/eventhubs/consumergroups</span> | <span style="text-wrap:nowrap;">cg-app</span> | Dedicated consumer group for each consuming application |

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

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Event Hubs diagnostic logs |

<hr />
