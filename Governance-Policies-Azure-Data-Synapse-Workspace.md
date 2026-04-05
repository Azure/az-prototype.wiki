# Synapse Workspace
Governance policies for Synapse Workspace

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Synapse Workspace with managed VNet and private endpoints | Fully isolated Synapse workspace with CMK, managed VNet, and Entra auth |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy Synapse without managed virtual network | Enable managedVirtualNetwork to isolate Spark and pipeline traffic |
| Do not use SQL authentication for Synapse SQL pools | Enable Entra-only authentication via azureADOnlyAuthentications |

### References

- [Synapse Analytics security](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-vnet)
- [Synapse private endpoints](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-private-endpoints)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-SYN-001](#AZ-SYN-001)</span> | Required | Deploy Synapse Workspace with managed VNet, managed identity, and public access disabled |
| <span style="text-wrap:nowrap;">[AZ-SYN-002](#AZ-SYN-002)</span> | Required | Configure Entra-only authentication for Synapse SQL pools |
| <span style="text-wrap:nowrap;">[AZ-SYN-003](#AZ-SYN-003)</span> | Required | Create private endpoints for all Synapse endpoints (SQL, SqlOnDemand, Dev) |
| <span style="text-wrap:nowrap;">[AZ-SYN-004](#AZ-SYN-004)</span> | Recommended | Enable diagnostic settings for Synapse workspace audit logs |

<hr />

## AZ-SYN-001
Deploy Synapse Workspace with managed VNet, managed identity, and public access disabled

**Severity:** Required  
**Rationale:** Managed VNet isolates Spark/pipeline traffic; managed identity eliminates credential management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Storage/storageAccounts</span> | <span style="text-wrap:nowrap;">st-synapse-datalake</span> | ADLS Gen2 storage account serving as the default data lake for Synapse |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-synapse-sql, pe-synapse-sqlod, pe-synapse-dev</span> | Private endpoints for Synapse SQL, SqlOnDemand, and Dev endpoints |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.sql.azuresynapse.net</span> | Private DNS zones for Synapse SQL, Dev, and workspace endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">kv-cmk</span> | Key Vault storing customer-managed encryption keys for Synapse workspace |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-synapse</span> | Diagnostic settings routing RBAC, gateway, and pipeline logs to Log Analytics |

<hr />

## AZ-SYN-002
Configure Entra-only authentication for Synapse SQL pools

**Severity:** Required  
**Rationale:** SQL auth with passwords is less secure than Entra identity-based authentication  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Synapse/workspaces/administrators</span> | <span style="text-wrap:nowrap;">activeDirectory</span> | Entra ID admin assignment for Synapse workspace SQL pools |

<hr />

## AZ-SYN-003
Create private endpoints for all Synapse endpoints (SQL, SqlOnDemand, Dev)

**Severity:** Required  
**Rationale:** Synapse has three endpoints that all need private connectivity for full isolation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.sql.azuresynapse.net</span> | Private DNS zone for Synapse SQL endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.dev.azuresynapse.net</span> | Private DNS zone for Synapse Dev (Studio) endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.azuresynapse.net</span> | Private DNS zone for Synapse workspace management endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints/privateDnsZoneGroups</span> | <span style="text-wrap:nowrap;">default</span> | DNS zone group registering Synapse private endpoint DNS records |

<hr />

## AZ-SYN-004
Enable diagnostic settings for Synapse workspace audit logs

**Severity:** Recommended  
**Rationale:** Audit logs track user activities, SQL queries, and pipeline executions  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Synapse/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Synapse workspace diagnostic logs |

<hr />
