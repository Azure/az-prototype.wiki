# Databricks
Governance policies for Databricks

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Databricks Premium with VNet injection and private endpoints</td><td>Fully isolated Databricks workspace with no public IPs and workspace-level encryption</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy Databricks without VNet injection</td><td>Use customVirtualNetworkId parameter with dedicated subnets</td></tr>
<tr><td>Do not use Standard SKU for production</td><td>Use Premium SKU for RBAC, audit logging, and CMK support</td></tr>
</tbody>
</table>

### References

- [Databricks VNet injection](https://learn.microsoft.com/azure/databricks/administration-guide/cloud-configurations/azure/vnet-inject)
- [Databricks security best practices](https://learn.microsoft.com/azure/databricks/security/best-practices)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-DBR-001">AZ-DBR-001</a></td><td>Required</td><td>Deploy Databricks workspace with Premium SKU, VNet injection, and public access disabled</td></tr>
<tr><td><a href="#AZ-DBR-002">AZ-DBR-002</a></td><td>Required</td><td>Create two dedicated subnets delegated to Databricks with required NSG rules</td></tr>
<tr><td><a href="#AZ-DBR-003">AZ-DBR-003</a></td><td>Recommended</td><td>Create private endpoints for workspace UI/API and browser authentication</td></tr>
<tr><td><a href="#AZ-DBR-004">AZ-DBR-004</a></td><td>Recommended</td><td>Enable diagnostic settings for Databricks workspace</td></tr>
</tbody>
</table>

<hr />

## AZ-DBR-001
Deploy Databricks workspace with Premium SKU, VNet injection, and public access disabled

**Severity:** Required  
**Rationale:** Premium SKU provides RBAC, audit logging, and CMK; VNet injection isolates cluster traffic  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/virtualNetworks/subnets</td><td>snet-dbr-public, snet-dbr-private</td><td>Two delegated subnets for Databricks cluster nodes (public and private)</td></tr>
<tr><td>Microsoft.Network/networkSecurityGroups</td><td>nsg-dbr</td><td>NSG with Databricks-required inbound/outbound rules on both subnets</td></tr>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-dbr-ui-api, pe-dbr-browser</td><td>Private endpoints for Databricks workspace UI/API and browser authentication</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.azuredatabricks.net</td><td>Private DNS zone for Databricks workspace private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-databricks</td><td>Diagnostic settings routing workspace and cluster logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-DBR-002
Create two dedicated subnets delegated to Databricks with required NSG rules

**Severity:** Required  
**Rationale:** Databricks requires separate public and private subnets with specific NSG rules for cluster communication  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/networkSecurityGroups</td><td>nsg-dbr</td><td>NSG with required Databricks communication rules for delegated subnets</td></tr>
</tbody>
</table>

<hr />

## AZ-DBR-003
Create private endpoints for workspace UI/API and browser authentication

**Severity:** Recommended  
**Rationale:** Private endpoints ensure all workspace access stays on the private network  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.azuredatabricks.net</td><td>Private DNS zone for Databricks private endpoint name resolution</td></tr>
<tr><td>Microsoft.Network/privateEndpoints/privateDnsZoneGroups</td><td>default</td><td>DNS zone group registering Databricks private endpoint records</td></tr>
</tbody>
</table>

<hr />

## AZ-DBR-004
Enable diagnostic settings for Databricks workspace

**Severity:** Recommended  
**Rationale:** Track workspace access, job runs, cluster events, and notebook executions  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Databricks/workspaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Databricks diagnostic logs</td></tr>
</tbody>
</table>

<hr />
