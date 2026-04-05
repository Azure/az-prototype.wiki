# Log Analytics
Governance policies for Log Analytics

**Domain:** `azure-monitoring`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Log Analytics Workspace with private endpoint</td><td>Complete Log Analytics deployment with PerGB2018 SKU, private access, and DNS configuration</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy resources without routing diagnostics to Log Analytics</td><td>Create diagnostic settings on every PaaS resource pointing to the shared workspace</td></tr>
<tr><td>Do not use Free SKU for shared workspaces</td><td>Use PerGB2018 for predictable pricing and full feature set</td></tr>
</tbody>
</table>

### References

- [Log Analytics workspace overview](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-workspace-overview)
- [Azure Monitor private link](https://learn.microsoft.com/azure/azure-monitor/logs/private-link-security)
- [Log Analytics pricing](https://learn.microsoft.com/azure/azure-monitor/logs/cost-logs)

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-LA-001">AZ-LA-001</a></td><td>Required</td><td>Create Log Analytics Workspace with PerGB2018 SKU and appropriate retention</td></tr>
<tr><td><a href="#AZ-LA-002">AZ-LA-002</a></td><td>Required</td><td>Output workspace ID and customer ID for downstream diagnostic settings</td></tr>
<tr><td><a href="#AZ-LA-003">AZ-LA-003</a></td><td>Recommended</td><td>Set retention to 30 days for POC, 90 days for production</td></tr>
</tbody>
</table>

<hr />

## AZ-LA-001
Create Log Analytics Workspace with PerGB2018 SKU and appropriate retention

**Severity:** Required  
**Rationale:** PerGB2018 is the standard pricing tier; retention controls cost and compliance requirements  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.OperationalInsights/workspaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-log-analytics</td><td>Private endpoint for Log Analytics ingestion — required when publicNetworkAccessForIngestion is Disabled</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.oms.opinsights.azure.com</td><td>Private DNS zones for Log Analytics private endpoint resolution (requires multiple zones)</td></tr>
</tbody>
</table>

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
