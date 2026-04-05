# Managed Grafana
Governance policies for Managed Grafana

**Domain:** `azure-management`

### Patterns

| Name | Description |
| ---- | ----------- |
| Managed Grafana with private endpoint and Azure Monitor integration | Standard Grafana with private access, managed identity, zone redundancy, and Azure Monitor data sources |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not enable API key authentication | Set apiKey to Disabled and use Microsoft Entra ID authentication |
| Do not configure data sources with stored credentials | Use managed identity with Monitoring Reader role for Azure Monitor data sources |

### References

- [Azure Managed Grafana documentation](https://learn.microsoft.com/azure/managed-grafana/overview)
- [Managed Grafana authentication](https://learn.microsoft.com/azure/managed-grafana/how-to-authentication-permissions)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-GRF-001](#AZ-GRF-001)</span> | Required | Deploy Azure Managed Grafana with managed identity, deterministic outbound IP, and no public access |
| <span style="text-wrap:nowrap;">[AZ-GRF-002](#AZ-GRF-002)</span> | Required | Disable API key authentication — use Microsoft Entra ID only |
| <span style="text-wrap:nowrap;">[AZ-GRF-003](#AZ-GRF-003)</span> | Recommended | Enable zone redundancy for high availability |
| <span style="text-wrap:nowrap;">[AZ-GRF-004](#AZ-GRF-004)</span> | Recommended | Grant Grafana managed identity Monitoring Reader role on all data sources |

<hr />

## AZ-GRF-001
Deploy Azure Managed Grafana with managed identity, deterministic outbound IP, and no public access

**Severity:** Required  
**Rationale:** Grafana dashboards access sensitive metrics; managed identity secures data source connections, deterministic IP enables firewall rules  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Dashboard/grafana

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-grafana</span> | Private endpoint for Managed Grafana to secure dashboard access |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.grafana.azure.com</span> | Private DNS zone for Managed Grafana private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Grafana Admin / Editor / Viewer</span> | RBAC role assignments for Grafana dashboard access — use Viewer for read-only, Editor for dashboard creation |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Monitoring Reader on data sources</span> | Grant Grafana managed identity Monitoring Reader on Log Analytics and Azure Monitor workspaces |

<hr />

## AZ-GRF-002
Disable API key authentication — use Microsoft Entra ID only

**Severity:** Required  
**Rationale:** API keys bypass Entra ID authentication and cannot be audited per-user  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Dashboard/grafana

<hr />

## AZ-GRF-003
Enable zone redundancy for high availability

**Severity:** Recommended  
**Rationale:** Zone redundancy ensures dashboard availability during availability zone failures  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Dashboard/grafana

<hr />

## AZ-GRF-004
Grant Grafana managed identity Monitoring Reader role on all data sources

**Severity:** Recommended  
**Rationale:** Managed identity access to Azure Monitor eliminates credential management for data source connections  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Dashboard/grafana

<hr />
