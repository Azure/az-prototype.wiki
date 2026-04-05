# Log Analytics
Governance policies for Log Analytics

**Domain:** `azure-monitoring`

### Patterns

| Name | Description |
| ---- | ----------- |
| Log Analytics Workspace with private endpoint | Complete Log Analytics deployment with PerGB2018 SKU, private access, and DNS configuration |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy resources without routing diagnostics to Log Analytics | Create diagnostic settings on every PaaS resource pointing to the shared workspace |
| Do not use Free SKU for shared workspaces | Use PerGB2018 for predictable pricing and full feature set |

### References

- [Log Analytics workspace overview](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-workspace-overview)
- [Azure Monitor private link](https://learn.microsoft.com/azure/azure-monitor/logs/private-link-security)
- [Log Analytics pricing](https://learn.microsoft.com/azure/azure-monitor/logs/cost-logs)

<hr />

### Checks (3)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-LA-001](#AZ-LA-001)</span> | Required | Create Log Analytics Workspace with PerGB2018 SKU and appropriate retention |
| <span style="text-wrap:nowrap;">[AZ-LA-002](#AZ-LA-002)</span> | Required | Output workspace ID and customer ID for downstream diagnostic settings |
| <span style="text-wrap:nowrap;">[AZ-LA-003](#AZ-LA-003)</span> | Recommended | Set retention to 30 days for POC, 90 days for production |

<hr />

## AZ-LA-001
Create Log Analytics Workspace with PerGB2018 SKU and appropriate retention

**Severity:** Required  
**Rationale:** PerGB2018 is the standard pricing tier; retention controls cost and compliance requirements  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.OperationalInsights/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-log-analytics</span> | Private endpoint for Log Analytics ingestion — required when publicNetworkAccessForIngestion is Disabled |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.oms.opinsights.azure.com</span> | Private DNS zones for Log Analytics private endpoint resolution (requires multiple zones) |

<hr />

## AZ-LA-002
Output workspace ID and customer ID for downstream diagnostic settings

**Severity:** Required  
**Rationale:** All PaaS resources need the workspace ID for diagnostic settings; Container Apps need the customer ID  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />

## AZ-LA-003
Set retention to 30 days for POC, 90 days for production

**Severity:** Recommended  
**Rationale:** Longer retention increases cost; 30 days is sufficient for POC troubleshooting  
**Agents:** `cloud-architect, cost-analyst`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />
