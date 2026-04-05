# Stream Analytics
Governance policies for Stream Analytics

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Stream Analytics job with managed identity and diagnostics</td><td>Production ASA job using managed identity for all connections</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use connection strings for input/output authentication</td><td>Use managed identity (authenticationMode: Msi) for all data connections</td></tr>
<tr><td>Do not set outputErrorPolicy to Drop without explicit error handling</td><td>Use Stop policy and configure alerts on error metrics</td></tr>
</tbody>
</table>

### References

- [Stream Analytics documentation](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-introduction)
- [Stream Analytics managed identity](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-managed-identities-overview)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-ASA-001">AZ-ASA-001</a></td><td>Required</td><td>Deploy Stream Analytics job with Standard SKU, managed identity, and secure networking</td></tr>
<tr><td><a href="#AZ-ASA-002">AZ-ASA-002</a></td><td>Required</td><td>Use managed identity for all input and output connections</td></tr>
<tr><td><a href="#AZ-ASA-003">AZ-ASA-003</a></td><td>Recommended</td><td>Deploy Stream Analytics in a dedicated cluster for VNet isolation</td></tr>
<tr><td><a href="#AZ-ASA-004">AZ-ASA-004</a></td><td>Recommended</td><td>Enable diagnostic settings for Stream Analytics job metrics and logs</td></tr>
</tbody>
</table>

<hr />

## AZ-ASA-001
Deploy Stream Analytics job with Standard SKU, managed identity, and secure networking

**Severity:** Required  
**Rationale:** Managed identity eliminates connection strings; Standard SKU supports production workloads  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.StreamAnalytics/streamingJobs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Storage/storageAccounts</td><td>st-asa-checkpoint</td><td>Storage account for Stream Analytics job checkpointing and state storage</td></tr>
<tr><td>Microsoft.StreamAnalytics/streamingJobs/inputs</td><td>asa-input</td><td>Input binding connecting the job to its event source (Event Hub, IoT Hub, etc.)</td></tr>
<tr><td>Microsoft.StreamAnalytics/streamingJobs/outputs</td><td>asa-output</td><td>Output binding connecting the job to its destination (Cosmos DB, SQL, Blob, etc.)</td></tr>
<tr><td>Microsoft.StreamAnalytics/clusters</td><td>asa-cluster</td><td>Dedicated cluster for VNet isolation of Stream Analytics jobs</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-asa</td><td>Diagnostic settings routing execution and authoring logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-ASA-002
Use managed identity for all input and output connections

**Severity:** Required  
**Rationale:** Connection strings with keys are insecure and hard to rotate; managed identity is zero-credential  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.StreamAnalytics/streamingJobs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>ASA Data Reader/Sender</td><td>Data reader/sender roles granting ASA managed identity access to input/output resources</td></tr>
</tbody>
</table>

<hr />

## AZ-ASA-003
Deploy Stream Analytics in a dedicated cluster for VNet isolation

**Severity:** Recommended  
**Rationale:** Dedicated clusters support private endpoints and VNet integration for network isolation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.StreamAnalytics/streamingJobs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-asa-cluster</td><td>Private endpoints connecting the ASA cluster to input and output resources</td></tr>
</tbody>
</table>

<hr />

## AZ-ASA-004
Enable diagnostic settings for Stream Analytics job metrics and logs

**Severity:** Recommended  
**Rationale:** Monitor watermark delay, input/output events, and runtime errors  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.StreamAnalytics/streamingJobs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Stream Analytics diagnostic data</td></tr>
</tbody>
</table>

<hr />
