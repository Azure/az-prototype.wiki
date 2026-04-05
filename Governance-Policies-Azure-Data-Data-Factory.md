# Data Factory
Governance policies for Data Factory

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Data Factory with managed VNet and Key Vault integration</td><td>Production ADF with managed IR, private endpoints, and Key Vault for secrets</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not store credentials in Data Factory linked service definitions</td><td>Use Key Vault linked service with managed identity for all secrets</td></tr>
<tr><td>Do not use the public Azure IR for production data movement</td><td>Configure managed virtual network integration runtime</td></tr>
</tbody>
</table>

### References

- [Data Factory documentation](https://learn.microsoft.com/azure/data-factory/introduction)
- [Data Factory managed virtual network](https://learn.microsoft.com/azure/data-factory/managed-virtual-network-private-endpoint)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-ADF-001">AZ-ADF-001</a></td><td>Required</td><td>Deploy Data Factory with managed identity, managed VNet integration, and public access disabled</td></tr>
<tr><td><a href="#AZ-ADF-002">AZ-ADF-002</a></td><td>Required</td><td>Configure managed virtual network for integration runtime</td></tr>
<tr><td><a href="#AZ-ADF-003">AZ-ADF-003</a></td><td>Required</td><td>Use Key Vault linked service for all secrets and connection strings</td></tr>
<tr><td><a href="#AZ-ADF-004">AZ-ADF-004</a></td><td>Recommended</td><td>Enable diagnostic settings for pipeline runs and activity logs</td></tr>
</tbody>
</table>

<hr />

## AZ-ADF-001
Deploy Data Factory with managed identity, managed VNet integration, and public access disabled

**Severity:** Required  
**Rationale:** Managed VNet isolates integration runtime traffic; managed identity eliminates stored credentials  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-adf</td><td>Private endpoint for Data Factory data plane with groupId 'dataFactory'</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.datafactory.azure.net</td><td>Private DNS zone for Data Factory data plane endpoint resolution</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.adf.azure.com</td><td>Private DNS zone for Data Factory portal (authoring) endpoint resolution</td></tr>
<tr><td>Microsoft.DataFactory/factories/managedVirtualNetworks</td><td>default</td><td>Managed virtual network isolating integration runtime data movement traffic</td></tr>
<tr><td>Microsoft.DataFactory/factories/integrationRuntimes</td><td>AutoResolveIntegrationRuntime</td><td>Managed VNet integration runtime for secure data movement</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-adf</td><td>Diagnostic settings routing pipeline and activity logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-ADF-002
Configure managed virtual network for integration runtime

**Severity:** Required  
**Rationale:** Managed VNet ensures all data movement traffic stays within Azure backbone and supports managed private endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</td><td>mpe-datasource</td><td>Managed private endpoint connecting ADF integration runtime to data sources</td></tr>
</tbody>
</table>

<hr />

## AZ-ADF-003
Use Key Vault linked service for all secrets and connection strings

**Severity:** Required  
**Rationale:** Storing credentials in ADF linked services is insecure; Key Vault centralizes secret management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.KeyVault/vaults</td><td>kv-secrets</td><td>Key Vault storing secrets and connection strings referenced by ADF linked services</td></tr>
</tbody>
</table>

<hr />

## AZ-ADF-004
Enable diagnostic settings for pipeline runs and activity logs

**Severity:** Recommended  
**Rationale:** Monitor pipeline execution, trigger events, and integration runtime status for operational insight  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Data Factory diagnostic logs</td></tr>
</tbody>
</table>

<hr />
