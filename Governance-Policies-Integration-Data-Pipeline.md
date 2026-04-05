# Data Pipeline
Governance policies for Data Pipeline

**Domain:** `integration`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Data Factory to SQL and Storage with managed identity</td><td>ADF with managed VNet IR, managed private endpoints to SQL and Storage, Key Vault for secrets</td></tr>
<tr><td>Synapse with ADLS Gen2 data lake</td><td>Synapse workspace with ADLS Gen2 default storage, managed private endpoints, and Storage Blob Data Contributor role</td></tr>
<tr><td>Databricks with Key Vault secret scope</td><td>Databricks Premium workspace with Key Vault-backed secret scope via REST API, RBAC authorization</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not store credentials in Data Factory or Synapse linked service definitions</td><td>Use managed identity with RBAC roles or Key Vault references for all data source connections</td></tr>
<tr><td>Do not use public endpoints for data movement between services</td><td>Use managed private endpoints (ADF/Synapse) or private endpoints with private DNS zones</td></tr>
<tr><td>Do not use Databricks-managed secret scopes in production</td><td>Use Key Vault-backed secret scopes with RBAC authorization and audit logging</td></tr>
</tbody>
</table>

### References

- [Data Factory managed private endpoints](https://learn.microsoft.com/azure/data-factory/managed-virtual-network-private-endpoint)
- [Synapse managed private endpoints](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-private-endpoints)
- [Databricks Key Vault-backed secret scopes](https://learn.microsoft.com/azure/databricks/security/secrets/secret-scopes)
- [Data Factory identity-based authentication](https://learn.microsoft.com/azure/data-factory/connector-azure-blob-storage#managed-identity)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#CC-INT-DP-001">CC-INT-DP-001</a></td><td>Required</td><td>Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials</td></tr>
<tr><td><a href="#CC-INT-DP-002">CC-INT-DP-002</a></td><td>Required</td><td>Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints</td></tr>
<tr><td><a href="#CC-INT-DP-003">CC-INT-DP-003</a></td><td>Required</td><td>Configure Databricks workspace with Key Vault-backed secret scope for secure credential access</td></tr>
<tr><td><a href="#CC-INT-DP-004">CC-INT-DP-004</a></td><td>Required</td><td>Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+</td></tr>
</tbody>
</table>

<hr />

## CC-INT-DP-001
Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials

**Severity:** Required  
**Rationale:** Managed identity eliminates credential rotation burden and prevents secret sprawl across linked services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DataFactory/factories
- Microsoft.Synapse/workspaces
- Microsoft.Databricks/workspaces
- Microsoft.Storage/storageAccounts
- Microsoft.Sql/servers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.DataFactory/factories/managedVirtualNetworks</td><td>default</td><td>Managed VNet for ADF to enable managed private endpoints</td></tr>
<tr><td>Microsoft.DataFactory/factories/integrationRuntimes</td><td>ManagedVNetIR</td><td>Managed VNet integration runtime — all data movement stays on Azure backbone</td></tr>
<tr><td>Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</td><td>mpe-sql</td><td>Managed private endpoint from ADF to SQL Database</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>adf-storage-contributor</td><td>Storage Blob Data Contributor role for ADF managed identity</td></tr>
</tbody>
</table>

<hr />

## CC-INT-DP-002
Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints

**Severity:** Required  
**Rationale:** Synapse requires a default data lake for workspace artifacts; managed identity eliminates storage account keys in configuration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.DataFactory/factories
- Microsoft.Synapse/workspaces
- Microsoft.Databricks/workspaces
- Microsoft.Storage/storageAccounts
- Microsoft.Sql/servers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Storage/storageAccounts</td><td>synapse-data-lake</td><td>ADLS Gen2 storage account (isHnsEnabled: true) for Synapse default data lake</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>synapse-storage-contributor</td><td>Storage Blob Data Contributor role for Synapse managed identity on data lake</td></tr>
<tr><td>Microsoft.Synapse/workspaces/managedVirtualNetworks/managedPrivateEndpoints</td><td>mpe-datalake-dfs</td><td>Managed private endpoint for Synapse to access data lake DFS endpoint</td></tr>
</tbody>
</table>

<hr />

## CC-INT-DP-003
Configure Databricks workspace with Key Vault-backed secret scope for secure credential access

**Severity:** Required  
**Rationale:** Databricks secret scopes backed by Key Vault centralize secret management; Azure-managed scopes lack audit trail and rotation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DataFactory/factories
- Microsoft.Synapse/workspaces
- Microsoft.Databricks/workspaces
- Microsoft.Storage/storageAccounts
- Microsoft.Sql/servers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.KeyVault/vaults</td><td>dbr-key-vault</td><td>Key Vault with RBAC authorization for Databricks secret scope backing store</td></tr>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-dbr-kv</td><td>Private endpoint for Key Vault access from Databricks VNet</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>dbr-kv-secrets-user</td><td>Key Vault Secrets User role (4633458b) for Databricks workspace identity</td></tr>
</tbody>
</table>

<hr />

## CC-INT-DP-004
Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+

**Severity:** Required  
**Rationale:** Data in transit between services must be encrypted and routed privately to prevent interception and exfiltration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, security-reviewer`

### Targets

- Microsoft.DataFactory/factories
- Microsoft.Synapse/workspaces
- Microsoft.Databricks/workspaces
- Microsoft.Storage/storageAccounts
- Microsoft.Sql/servers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-sql</td><td>Private endpoint for SQL Server with groupId 'sqlServer'</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.database.windows.net</td><td>Private DNS zone for SQL Server private endpoint resolution</td></tr>
</tbody>
</table>

<hr />
