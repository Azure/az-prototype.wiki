# Databricks
Governance policies for Databricks

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Databricks Premium with VNet injection and private endpoints | Fully isolated Databricks workspace with no public IPs and workspace-level encryption |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy Databricks without VNet injection | Use customVirtualNetworkId parameter with dedicated subnets |
| Do not use Standard SKU for production | Use Premium SKU for RBAC, audit logging, and CMK support |

### References

- [Databricks VNet injection](https://learn.microsoft.com/azure/databricks/administration-guide/cloud-configurations/azure/vnet-inject)
- [Databricks security best practices](https://learn.microsoft.com/azure/databricks/security/best-practices)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-DBR-001](#AZ-DBR-001)</span> | Required | Deploy Databricks workspace with Premium SKU, VNet injection, and public access disabled |
| <span style="text-wrap:nowrap;">[AZ-DBR-002](#AZ-DBR-002)</span> | Required | Create two dedicated subnets delegated to Databricks with required NSG rules |
| <span style="text-wrap:nowrap;">[AZ-DBR-003](#AZ-DBR-003)</span> | Recommended | Create private endpoints for workspace UI/API and browser authentication |
| <span style="text-wrap:nowrap;">[AZ-DBR-004](#AZ-DBR-004)</span> | Recommended | Enable diagnostic settings for Databricks workspace |

<hr />

## AZ-DBR-001
Deploy Databricks workspace with Premium SKU, VNet injection, and public access disabled

**Severity:** Required  
**Rationale:** Premium SKU provides RBAC, audit logging, and CMK; VNet injection isolates cluster traffic  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks/subnets</span> | <span style="text-wrap:nowrap;">snet-dbr-public, snet-dbr-private</span> | Two delegated subnets for Databricks cluster nodes (public and private) |
| <span style="text-wrap:nowrap;">Microsoft.Network/networkSecurityGroups</span> | <span style="text-wrap:nowrap;">nsg-dbr</span> | NSG with Databricks-required inbound/outbound rules on both subnets |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-dbr-ui-api, pe-dbr-browser</span> | Private endpoints for Databricks workspace UI/API and browser authentication |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.azuredatabricks.net</span> | Private DNS zone for Databricks workspace private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-databricks</span> | Diagnostic settings routing workspace and cluster logs to Log Analytics |

<hr />

## AZ-DBR-002
Create two dedicated subnets delegated to Databricks with required NSG rules

**Severity:** Required  
**Rationale:** Databricks requires separate public and private subnets with specific NSG rules for cluster communication  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/networkSecurityGroups</span> | <span style="text-wrap:nowrap;">nsg-dbr</span> | NSG with required Databricks communication rules for delegated subnets |

<hr />

## AZ-DBR-003
Create private endpoints for workspace UI/API and browser authentication

**Severity:** Recommended  
**Rationale:** Private endpoints ensure all workspace access stays on the private network  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.azuredatabricks.net</span> | Private DNS zone for Databricks private endpoint name resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints/privateDnsZoneGroups</span> | <span style="text-wrap:nowrap;">default</span> | DNS zone group registering Databricks private endpoint records |

<hr />

## AZ-DBR-004
Enable diagnostic settings for Databricks workspace

**Severity:** Recommended  
**Rationale:** Track workspace access, job runs, cluster events, and notebook executions  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Databricks diagnostic logs |

<hr />
