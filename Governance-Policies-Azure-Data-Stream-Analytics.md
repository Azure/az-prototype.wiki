# Stream Analytics
Governance policies for Stream Analytics

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Stream Analytics job with managed identity and diagnostics | Production ASA job using managed identity for all connections |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use connection strings for input/output authentication | Use managed identity (authenticationMode: Msi) for all data connections |
| Do not set outputErrorPolicy to Drop without explicit error handling | Use Stop policy and configure alerts on error metrics |

### References

- [Stream Analytics documentation](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-introduction)
- [Stream Analytics managed identity](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-managed-identities-overview)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-ASA-001](#AZ-ASA-001)</span> | Required | Deploy Stream Analytics job with Standard SKU, managed identity, and secure networking |
| <span style="text-wrap:nowrap;">[AZ-ASA-002](#AZ-ASA-002)</span> | Required | Use managed identity for all input and output connections |
| <span style="text-wrap:nowrap;">[AZ-ASA-003](#AZ-ASA-003)</span> | Recommended | Deploy Stream Analytics in a dedicated cluster for VNet isolation |
| <span style="text-wrap:nowrap;">[AZ-ASA-004](#AZ-ASA-004)</span> | Recommended | Enable diagnostic settings for Stream Analytics job metrics and logs |

<hr />

## AZ-ASA-001
Deploy Stream Analytics job with Standard SKU, managed identity, and secure networking

**Severity:** Required  
**Rationale:** Managed identity eliminates connection strings; Standard SKU supports production workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.StreamAnalytics/streamingJobs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">st-asa-checkpoint</span> | Storage account for Stream Analytics job checkpointing and state storage |
| <span style="text-wrap:nowrap;">Microsoft.StreamAnalytics/streamingJobs/inputs</span> | <span style="text-wrap:nowrap;">asa-input</span> | Input binding connecting the job to its event source (Event Hub, IoT Hub, etc.) |
| <span style="text-wrap:nowrap;">Microsoft.StreamAnalytics/streamingJobs/outputs</span> | <span style="text-wrap:nowrap;">asa-output</span> | Output binding connecting the job to its destination (Cosmos DB, SQL, Blob, etc.) |
| <span style="text-wrap:nowrap;">Microsoft.StreamAnalytics/clusters</span> | <span style="text-wrap:nowrap;">asa-cluster</span> | Dedicated cluster for VNet isolation of Stream Analytics jobs |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-asa</span> | Diagnostic settings routing execution and authoring logs to Log Analytics |

<hr />

## AZ-ASA-002
Use managed identity for all input and output connections

**Severity:** Required  
**Rationale:** Connection strings with keys are insecure and hard to rotate; managed identity is zero-credential  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.StreamAnalytics/streamingJobs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">ASA Data Reader/Sender</span> | Data reader/sender roles granting ASA managed identity access to input/output resources |

<hr />

## AZ-ASA-003
Deploy Stream Analytics in a dedicated cluster for VNet isolation

**Severity:** Recommended  
**Rationale:** Dedicated clusters support private endpoints and VNet integration for network isolation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.StreamAnalytics/streamingJobs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-asa-cluster</span> | Private endpoints connecting the ASA cluster to input and output resources |

<hr />

## AZ-ASA-004
Enable diagnostic settings for Stream Analytics job metrics and logs

**Severity:** Recommended  
**Rationale:** Monitor watermark delay, input/output events, and runtime errors  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.StreamAnalytics/streamingJobs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Stream Analytics diagnostic data |

<hr />
