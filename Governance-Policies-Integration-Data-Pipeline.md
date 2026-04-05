# Data Pipeline
Governance policies for Data Pipeline

**Domain:** `integration`

### Patterns

| Name | Description |
| ---- | ----------- |
| Data Factory to SQL and Storage with managed identity | ADF with managed VNet IR, managed private endpoints to SQL and Storage, Key Vault for secrets |
| Synapse with ADLS Gen2 data lake | Synapse workspace with ADLS Gen2 default storage, managed private endpoints, and Storage Blob Data Contributor role |
| Databricks with Key Vault secret scope | Databricks Premium workspace with Key Vault-backed secret scope via REST API, RBAC authorization |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not store credentials in Data Factory or Synapse linked service definitions | Use managed identity with RBAC roles or Key Vault references for all data source connections |
| Do not use public endpoints for data movement between services | Use managed private endpoints (ADF/Synapse) or private endpoints with private DNS zones |
| Do not use Databricks-managed secret scopes in production | Use Key Vault-backed secret scopes with RBAC authorization and audit logging |

### References

- [Data Factory managed private endpoints](https://learn.microsoft.com/azure/data-factory/managed-virtual-network-private-endpoint)
- [Synapse managed private endpoints](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-private-endpoints)
- [Databricks Key Vault-backed secret scopes](https://learn.microsoft.com/azure/databricks/security/secrets/secret-scopes)
- [Data Factory identity-based authentication](https://learn.microsoft.com/azure/data-factory/connector-azure-blob-storage#managed-identity)

<hr />

### Checks (20)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[CC-INT-DP-001](#CC-INT-DP-001)</span> | Required | Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials |
| <span style="text-wrap:nowrap;">[CC-INT-DP-001](#CC-INT-DP-001)</span> | Required | Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials |
| <span style="text-wrap:nowrap;">[CC-INT-DP-001](#CC-INT-DP-001)</span> | Required | Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials |
| <span style="text-wrap:nowrap;">[CC-INT-DP-001](#CC-INT-DP-001)</span> | Required | Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials |
| <span style="text-wrap:nowrap;">[CC-INT-DP-001](#CC-INT-DP-001)</span> | Required | Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials |
| <span style="text-wrap:nowrap;">[CC-INT-DP-002](#CC-INT-DP-002)</span> | Required | Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints |
| <span style="text-wrap:nowrap;">[CC-INT-DP-002](#CC-INT-DP-002)</span> | Required | Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints |
| <span style="text-wrap:nowrap;">[CC-INT-DP-002](#CC-INT-DP-002)</span> | Required | Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints |
| <span style="text-wrap:nowrap;">[CC-INT-DP-002](#CC-INT-DP-002)</span> | Required | Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints |
| <span style="text-wrap:nowrap;">[CC-INT-DP-002](#CC-INT-DP-002)</span> | Required | Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints |
| <span style="text-wrap:nowrap;">[CC-INT-DP-003](#CC-INT-DP-003)</span> | Required | Configure Databricks workspace with Key Vault-backed secret scope for secure credential access |
| <span style="text-wrap:nowrap;">[CC-INT-DP-003](#CC-INT-DP-003)</span> | Required | Configure Databricks workspace with Key Vault-backed secret scope for secure credential access |
| <span style="text-wrap:nowrap;">[CC-INT-DP-003](#CC-INT-DP-003)</span> | Required | Configure Databricks workspace with Key Vault-backed secret scope for secure credential access |
| <span style="text-wrap:nowrap;">[CC-INT-DP-003](#CC-INT-DP-003)</span> | Required | Configure Databricks workspace with Key Vault-backed secret scope for secure credential access |
| <span style="text-wrap:nowrap;">[CC-INT-DP-003](#CC-INT-DP-003)</span> | Required | Configure Databricks workspace with Key Vault-backed secret scope for secure credential access |
| <span style="text-wrap:nowrap;">[CC-INT-DP-004](#CC-INT-DP-004)</span> | Required | Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+ |
| <span style="text-wrap:nowrap;">[CC-INT-DP-004](#CC-INT-DP-004)</span> | Required | Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+ |
| <span style="text-wrap:nowrap;">[CC-INT-DP-004](#CC-INT-DP-004)</span> | Required | Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+ |
| <span style="text-wrap:nowrap;">[CC-INT-DP-004](#CC-INT-DP-004)</span> | Required | Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+ |
| <span style="text-wrap:nowrap;">[CC-INT-DP-004](#CC-INT-DP-004)</span> | Required | Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+ |

<hr />

## CC-INT-DP-001
Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials

**Severity:** Required  
**Rationale:** Managed identity eliminates credential rotation burden and prevents secret sprawl across linked services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks</span> | <span style="text-wrap:nowrap;">default</span> | Managed VNet for ADF to enable managed private endpoints |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/integrationRuntimes</span> | <span style="text-wrap:nowrap;">ManagedVNetIR</span> | Managed VNet integration runtime — all data movement stays on Azure backbone |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-sql</span> | Managed private endpoint from ADF to SQL Database |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-storage</span> | Managed private endpoint from ADF to Storage Account |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">adf-storage-contributor</span> | Storage Blob Data Contributor role for ADF managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">adf-kv-secrets-user</span> | Key Vault Secrets User role (4633458b) for ADF managed identity |

<hr />

## CC-INT-DP-001
Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials

**Severity:** Required  
**Rationale:** Managed identity eliminates credential rotation burden and prevents secret sprawl across linked services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks</span> | <span style="text-wrap:nowrap;">default</span> | Managed VNet for ADF to enable managed private endpoints |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/integrationRuntimes</span> | <span style="text-wrap:nowrap;">ManagedVNetIR</span> | Managed VNet integration runtime — all data movement stays on Azure backbone |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-sql</span> | Managed private endpoint from ADF to SQL Database |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-storage</span> | Managed private endpoint from ADF to Storage Account |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">adf-storage-contributor</span> | Storage Blob Data Contributor role for ADF managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">adf-kv-secrets-user</span> | Key Vault Secrets User role (4633458b) for ADF managed identity |

<hr />

## CC-INT-DP-001
Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials

**Severity:** Required  
**Rationale:** Managed identity eliminates credential rotation burden and prevents secret sprawl across linked services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks</span> | <span style="text-wrap:nowrap;">default</span> | Managed VNet for ADF to enable managed private endpoints |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/integrationRuntimes</span> | <span style="text-wrap:nowrap;">ManagedVNetIR</span> | Managed VNet integration runtime — all data movement stays on Azure backbone |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-sql</span> | Managed private endpoint from ADF to SQL Database |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-storage</span> | Managed private endpoint from ADF to Storage Account |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">adf-storage-contributor</span> | Storage Blob Data Contributor role for ADF managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">adf-kv-secrets-user</span> | Key Vault Secrets User role (4633458b) for ADF managed identity |

<hr />

## CC-INT-DP-001
Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials

**Severity:** Required  
**Rationale:** Managed identity eliminates credential rotation burden and prevents secret sprawl across linked services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Storage/storageAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks</span> | <span style="text-wrap:nowrap;">default</span> | Managed VNet for ADF to enable managed private endpoints |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/integrationRuntimes</span> | <span style="text-wrap:nowrap;">ManagedVNetIR</span> | Managed VNet integration runtime — all data movement stays on Azure backbone |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-sql</span> | Managed private endpoint from ADF to SQL Database |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-storage</span> | Managed private endpoint from ADF to Storage Account |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">adf-storage-contributor</span> | Storage Blob Data Contributor role for ADF managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">adf-kv-secrets-user</span> | Key Vault Secrets User role (4633458b) for ADF managed identity |

<hr />

## CC-INT-DP-001
Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials

**Severity:** Required  
**Rationale:** Managed identity eliminates credential rotation burden and prevents secret sprawl across linked services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Sql/servers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks</span> | <span style="text-wrap:nowrap;">default</span> | Managed VNet for ADF to enable managed private endpoints |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/integrationRuntimes</span> | <span style="text-wrap:nowrap;">ManagedVNetIR</span> | Managed VNet integration runtime — all data movement stays on Azure backbone |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-sql</span> | Managed private endpoint from ADF to SQL Database |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-storage</span> | Managed private endpoint from ADF to Storage Account |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">adf-storage-contributor</span> | Storage Blob Data Contributor role for ADF managed identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">adf-kv-secrets-user</span> | Key Vault Secrets User role (4633458b) for ADF managed identity |

<hr />

## CC-INT-DP-002
Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints

**Severity:** Required  
**Rationale:** Synapse requires a default data lake for workspace artifacts; managed identity eliminates storage account keys in configuration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">synapse-data-lake</span> | ADLS Gen2 storage account (isHnsEnabled: true) for Synapse default data lake |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">synapse-storage-contributor</span> | Storage Blob Data Contributor role for Synapse managed identity on data lake |
| <span style="text-wrap:nowrap;">Microsoft.Synapse/workspaces/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-datalake-dfs</span> | Managed private endpoint for Synapse to access data lake DFS endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Synapse/workspaces/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-datalake-blob</span> | Managed private endpoint for Synapse to access data lake Blob endpoint |

<hr />

## CC-INT-DP-002
Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints

**Severity:** Required  
**Rationale:** Synapse requires a default data lake for workspace artifacts; managed identity eliminates storage account keys in configuration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">synapse-data-lake</span> | ADLS Gen2 storage account (isHnsEnabled: true) for Synapse default data lake |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">synapse-storage-contributor</span> | Storage Blob Data Contributor role for Synapse managed identity on data lake |
| <span style="text-wrap:nowrap;">Microsoft.Synapse/workspaces/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-datalake-dfs</span> | Managed private endpoint for Synapse to access data lake DFS endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Synapse/workspaces/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-datalake-blob</span> | Managed private endpoint for Synapse to access data lake Blob endpoint |

<hr />

## CC-INT-DP-002
Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints

**Severity:** Required  
**Rationale:** Synapse requires a default data lake for workspace artifacts; managed identity eliminates storage account keys in configuration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">synapse-data-lake</span> | ADLS Gen2 storage account (isHnsEnabled: true) for Synapse default data lake |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">synapse-storage-contributor</span> | Storage Blob Data Contributor role for Synapse managed identity on data lake |
| <span style="text-wrap:nowrap;">Microsoft.Synapse/workspaces/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-datalake-dfs</span> | Managed private endpoint for Synapse to access data lake DFS endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Synapse/workspaces/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-datalake-blob</span> | Managed private endpoint for Synapse to access data lake Blob endpoint |

<hr />

## CC-INT-DP-002
Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints

**Severity:** Required  
**Rationale:** Synapse requires a default data lake for workspace artifacts; managed identity eliminates storage account keys in configuration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Storage/storageAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">synapse-data-lake</span> | ADLS Gen2 storage account (isHnsEnabled: true) for Synapse default data lake |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">synapse-storage-contributor</span> | Storage Blob Data Contributor role for Synapse managed identity on data lake |
| <span style="text-wrap:nowrap;">Microsoft.Synapse/workspaces/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-datalake-dfs</span> | Managed private endpoint for Synapse to access data lake DFS endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Synapse/workspaces/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-datalake-blob</span> | Managed private endpoint for Synapse to access data lake Blob endpoint |

<hr />

## CC-INT-DP-002
Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints

**Severity:** Required  
**Rationale:** Synapse requires a default data lake for workspace artifacts; managed identity eliminates storage account keys in configuration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Sql/servers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">synapse-data-lake</span> | ADLS Gen2 storage account (isHnsEnabled: true) for Synapse default data lake |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">synapse-storage-contributor</span> | Storage Blob Data Contributor role for Synapse managed identity on data lake |
| <span style="text-wrap:nowrap;">Microsoft.Synapse/workspaces/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-datalake-dfs</span> | Managed private endpoint for Synapse to access data lake DFS endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Synapse/workspaces/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-datalake-blob</span> | Managed private endpoint for Synapse to access data lake Blob endpoint |

<hr />

## CC-INT-DP-003
Configure Databricks workspace with Key Vault-backed secret scope for secure credential access

**Severity:** Required  
**Rationale:** Databricks secret scopes backed by Key Vault centralize secret management; Azure-managed scopes lack audit trail and rotation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">dbr-key-vault</span> | Key Vault with RBAC authorization for Databricks secret scope backing store |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-dbr-kv</span> | Private endpoint for Key Vault access from Databricks VNet |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">dbr-kv-secrets-user</span> | Key Vault Secrets User role (4633458b) for Databricks workspace identity |

<hr />

## CC-INT-DP-003
Configure Databricks workspace with Key Vault-backed secret scope for secure credential access

**Severity:** Required  
**Rationale:** Databricks secret scopes backed by Key Vault centralize secret management; Azure-managed scopes lack audit trail and rotation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">dbr-key-vault</span> | Key Vault with RBAC authorization for Databricks secret scope backing store |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-dbr-kv</span> | Private endpoint for Key Vault access from Databricks VNet |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">dbr-kv-secrets-user</span> | Key Vault Secrets User role (4633458b) for Databricks workspace identity |

<hr />

## CC-INT-DP-003
Configure Databricks workspace with Key Vault-backed secret scope for secure credential access

**Severity:** Required  
**Rationale:** Databricks secret scopes backed by Key Vault centralize secret management; Azure-managed scopes lack audit trail and rotation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">dbr-key-vault</span> | Key Vault with RBAC authorization for Databricks secret scope backing store |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-dbr-kv</span> | Private endpoint for Key Vault access from Databricks VNet |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">dbr-kv-secrets-user</span> | Key Vault Secrets User role (4633458b) for Databricks workspace identity |

<hr />

## CC-INT-DP-003
Configure Databricks workspace with Key Vault-backed secret scope for secure credential access

**Severity:** Required  
**Rationale:** Databricks secret scopes backed by Key Vault centralize secret management; Azure-managed scopes lack audit trail and rotation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Storage/storageAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">dbr-key-vault</span> | Key Vault with RBAC authorization for Databricks secret scope backing store |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-dbr-kv</span> | Private endpoint for Key Vault access from Databricks VNet |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">dbr-kv-secrets-user</span> | Key Vault Secrets User role (4633458b) for Databricks workspace identity |

<hr />

## CC-INT-DP-003
Configure Databricks workspace with Key Vault-backed secret scope for secure credential access

**Severity:** Required  
**Rationale:** Databricks secret scopes backed by Key Vault centralize secret management; Azure-managed scopes lack audit trail and rotation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Sql/servers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">dbr-key-vault</span> | Key Vault with RBAC authorization for Databricks secret scope backing store |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-dbr-kv</span> | Private endpoint for Key Vault access from Databricks VNet |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">dbr-kv-secrets-user</span> | Key Vault Secrets User role (4633458b) for Databricks workspace identity |

<hr />

## CC-INT-DP-004
Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+

**Severity:** Required  
**Rationale:** Data in transit between services must be encrypted and routed privately to prevent interception and exfiltration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, security-reviewer`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-sql</span> | Private endpoint for SQL Server with groupId 'sqlServer' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-storage</span> | Private endpoint for Storage Account with groupId 'blob' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.database.windows.net</span> | Private DNS zone for SQL Server private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.blob.core.windows.net</span> | Private DNS zone for Storage Account blob private endpoint resolution |

<hr />

## CC-INT-DP-004
Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+

**Severity:** Required  
**Rationale:** Data in transit between services must be encrypted and routed privately to prevent interception and exfiltration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, security-reviewer`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-sql</span> | Private endpoint for SQL Server with groupId 'sqlServer' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-storage</span> | Private endpoint for Storage Account with groupId 'blob' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.database.windows.net</span> | Private DNS zone for SQL Server private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.blob.core.windows.net</span> | Private DNS zone for Storage Account blob private endpoint resolution |

<hr />

## CC-INT-DP-004
Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+

**Severity:** Required  
**Rationale:** Data in transit between services must be encrypted and routed privately to prevent interception and exfiltration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, security-reviewer`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-sql</span> | Private endpoint for SQL Server with groupId 'sqlServer' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-storage</span> | Private endpoint for Storage Account with groupId 'blob' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.database.windows.net</span> | Private DNS zone for SQL Server private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.blob.core.windows.net</span> | Private DNS zone for Storage Account blob private endpoint resolution |

<hr />

## CC-INT-DP-004
Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+

**Severity:** Required  
**Rationale:** Data in transit between services must be encrypted and routed privately to prevent interception and exfiltration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, security-reviewer`

### Targets

- Microsoft.Storage/storageAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-sql</span> | Private endpoint for SQL Server with groupId 'sqlServer' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-storage</span> | Private endpoint for Storage Account with groupId 'blob' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.database.windows.net</span> | Private DNS zone for SQL Server private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.blob.core.windows.net</span> | Private DNS zone for Storage Account blob private endpoint resolution |

<hr />

## CC-INT-DP-004
Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+

**Severity:** Required  
**Rationale:** Data in transit between services must be encrypted and routed privately to prevent interception and exfiltration  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, security-reviewer`

### Targets

- Microsoft.Sql/servers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-sql</span> | Private endpoint for SQL Server with groupId 'sqlServer' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-storage</span> | Private endpoint for Storage Account with groupId 'blob' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.database.windows.net</span> | Private DNS zone for SQL Server private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.blob.core.windows.net</span> | Private DNS zone for Storage Account blob private endpoint resolution |

<hr />
