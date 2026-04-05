# Data Factory
Governance policies for Data Factory

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Data Factory with managed VNet and Key Vault integration | Production ADF with managed IR, private endpoints, and Key Vault for secrets |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not store credentials in Data Factory linked service definitions | Use Key Vault linked service with managed identity for all secrets |
| Do not use the public Azure IR for production data movement | Configure managed virtual network integration runtime |

### References

- [Data Factory documentation](https://learn.microsoft.com/azure/data-factory/introduction)
- [Data Factory managed virtual network](https://learn.microsoft.com/azure/data-factory/managed-virtual-network-private-endpoint)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-ADF-001](#AZ-ADF-001)</span> | Required | Deploy Data Factory with managed identity, managed VNet integration, and public access disabled |
| <span style="text-wrap:nowrap;">[AZ-ADF-002](#AZ-ADF-002)</span> | Required | Configure managed virtual network for integration runtime |
| <span style="text-wrap:nowrap;">[AZ-ADF-003](#AZ-ADF-003)</span> | Required | Use Key Vault linked service for all secrets and connection strings |
| <span style="text-wrap:nowrap;">[AZ-ADF-004](#AZ-ADF-004)</span> | Recommended | Enable diagnostic settings for pipeline runs and activity logs |

<hr />

## AZ-ADF-001
Deploy Data Factory with managed identity, managed VNet integration, and public access disabled

**Severity:** Required  
**Rationale:** Managed VNet isolates integration runtime traffic; managed identity eliminates stored credentials  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-adf</span> | Private endpoint for Data Factory data plane with groupId 'dataFactory' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.datafactory.azure.net</span> | Private DNS zone for Data Factory data plane endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.adf.azure.com</span> | Private DNS zone for Data Factory portal (authoring) endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks</span> | <span style="text-wrap:nowrap;">default</span> | Managed virtual network isolating integration runtime data movement traffic |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/integrationRuntimes</span> | <span style="text-wrap:nowrap;">AutoResolveIntegrationRuntime</span> | Managed VNet integration runtime for secure data movement |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-adf</span> | Diagnostic settings routing pipeline and activity logs to Log Analytics |

<hr />

## AZ-ADF-002
Configure managed virtual network for integration runtime

**Severity:** Required  
**Rationale:** Managed VNet ensures all data movement traffic stays within Azure backbone and supports managed private endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.DataFactory/factories/managedVirtualNetworks/managedPrivateEndpoints</span> | <span style="text-wrap:nowrap;">mpe-datasource</span> | Managed private endpoint connecting ADF integration runtime to data sources |

<hr />

## AZ-ADF-003
Use Key Vault linked service for all secrets and connection strings

**Severity:** Required  
**Rationale:** Storing credentials in ADF linked services is insecure; Key Vault centralizes secret management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">kv-secrets</span> | Key Vault storing secrets and connection strings referenced by ADF linked services |

<hr />

## AZ-ADF-004
Enable diagnostic settings for pipeline runs and activity logs

**Severity:** Recommended  
**Rationale:** Monitor pipeline execution, trigger events, and integration runtime status for operational insight  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.DataFactory/factories

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Data Factory diagnostic logs |

<hr />
