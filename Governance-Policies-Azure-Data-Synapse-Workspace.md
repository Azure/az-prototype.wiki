# Synapse Workspace
Governance policies for Synapse Workspace

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Synapse Workspace with managed VNet and private endpoints</td><td>Fully isolated Synapse workspace with CMK, managed VNet, and Entra auth</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy Synapse without managed virtual network</td><td>Enable managedVirtualNetwork to isolate Spark and pipeline traffic</td></tr>
<tr><td>Do not use SQL authentication for Synapse SQL pools</td><td>Enable Entra-only authentication via azureADOnlyAuthentications</td></tr>
</tbody>
</table>

### References

- [Synapse Analytics security](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-vnet)
- [Synapse private endpoints](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-private-endpoints)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-SYN-001">AZ-SYN-001</a></td><td>Required</td><td>Deploy Synapse Workspace with managed VNet, managed identity, and public access disabled</td></tr>
<tr><td><a href="#AZ-SYN-002">AZ-SYN-002</a></td><td>Required</td><td>Configure Entra-only authentication for Synapse SQL pools</td></tr>
<tr><td><a href="#AZ-SYN-003">AZ-SYN-003</a></td><td>Required</td><td>Create private endpoints for all Synapse endpoints (SQL, SqlOnDemand, Dev)</td></tr>
<tr><td><a href="#AZ-SYN-004">AZ-SYN-004</a></td><td>Recommended</td><td>Enable diagnostic settings for Synapse workspace audit logs</td></tr>
</tbody>
</table>

<hr />

## AZ-SYN-001
Deploy Synapse Workspace with managed VNet, managed identity, and public access disabled

**Severity:** Required  
**Rationale:** Managed VNet isolates Spark/pipeline traffic; managed identity eliminates credential management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Storage/storageAccounts</td><td>st-synapse-datalake</td><td>ADLS Gen2 storage account serving as the default data lake for Synapse</td></tr>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-synapse-sql, pe-synapse-sqlod, pe-synapse-dev</td><td>Private endpoints for Synapse SQL, SqlOnDemand, and Dev endpoints</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.sql.azuresynapse.net</td><td>Private DNS zones for Synapse SQL, Dev, and workspace endpoint resolution</td></tr>
<tr><td>Microsoft.KeyVault/vaults</td><td>kv-cmk</td><td>Key Vault storing customer-managed encryption keys for Synapse workspace</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-synapse</td><td>Diagnostic settings routing RBAC, gateway, and pipeline logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-SYN-002
Configure Entra-only authentication for Synapse SQL pools

**Severity:** Required  
**Rationale:** SQL auth with passwords is less secure than Entra identity-based authentication  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Synapse/workspaces/administrators</td><td>activeDirectory</td><td>Entra ID admin assignment for Synapse workspace SQL pools</td></tr>
</tbody>
</table>

<hr />

## AZ-SYN-003
Create private endpoints for all Synapse endpoints (SQL, SqlOnDemand, Dev)

**Severity:** Required  
**Rationale:** Synapse has three endpoints that all need private connectivity for full isolation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.sql.azuresynapse.net</td><td>Private DNS zone for Synapse SQL endpoint resolution</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.dev.azuresynapse.net</td><td>Private DNS zone for Synapse Dev (Studio) endpoint resolution</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.azuresynapse.net</td><td>Private DNS zone for Synapse workspace management endpoint resolution</td></tr>
<tr><td>Microsoft.Network/privateEndpoints/privateDnsZoneGroups</td><td>default</td><td>DNS zone group registering Synapse private endpoint DNS records</td></tr>
</tbody>
</table>

<hr />

## AZ-SYN-004
Enable diagnostic settings for Synapse workspace audit logs

**Severity:** Recommended  
**Rationale:** Audit logs track user activities, SQL queries, and pipeline executions  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Synapse workspace diagnostic logs</td></tr>
</tbody>
</table>

<hr />
