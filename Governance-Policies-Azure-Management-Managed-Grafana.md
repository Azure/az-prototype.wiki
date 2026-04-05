# Managed Grafana
Governance policies for Managed Grafana

**Domain:** `azure-management`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Managed Grafana with private endpoint and Azure Monitor integration</td><td>Standard Grafana with private access, managed identity, zone redundancy, and Azure Monitor data sources</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not enable API key authentication</td><td>Set apiKey to Disabled and use Microsoft Entra ID authentication</td></tr>
<tr><td>Do not configure data sources with stored credentials</td><td>Use managed identity with Monitoring Reader role for Azure Monitor data sources</td></tr>
</tbody>
</table>

### References

- [Azure Managed Grafana documentation](https://learn.microsoft.com/azure/managed-grafana/overview)
- [Managed Grafana authentication](https://learn.microsoft.com/azure/managed-grafana/how-to-authentication-permissions)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-GRF-001">AZ-GRF-001</a></td><td>Required</td><td>Deploy Azure Managed Grafana with managed identity, deterministic outbound IP, and no public access</td></tr>
<tr><td><a href="#AZ-GRF-002">AZ-GRF-002</a></td><td>Required</td><td>Disable API key authentication — use Microsoft Entra ID only</td></tr>
<tr><td><a href="#AZ-GRF-003">AZ-GRF-003</a></td><td>Recommended</td><td>Enable zone redundancy for high availability</td></tr>
<tr><td><a href="#AZ-GRF-004">AZ-GRF-004</a></td><td>Recommended</td><td>Grant Grafana managed identity Monitoring Reader role on all data sources</td></tr>
</tbody>
</table>

<hr />

## AZ-GRF-001
Deploy Azure Managed Grafana with managed identity, deterministic outbound IP, and no public access

**Severity:** Required  
**Rationale:** Grafana dashboards access sensitive metrics; managed identity secures data source connections, deterministic IP enables firewall rules  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Dashboard/grafana

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-grafana</td><td>Private endpoint for Managed Grafana to secure dashboard access</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.grafana.azure.com</td><td>Private DNS zone for Managed Grafana private endpoint resolution</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Grafana Admin / Editor / Viewer</td><td>RBAC role assignments for Grafana dashboard access — use Viewer for read-only, Editor for dashboard creation</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Monitoring Reader on data sources</td><td>Grant Grafana managed identity Monitoring Reader on Log Analytics and Azure Monitor workspaces</td></tr>
</tbody>
</table>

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
