# Networking
Network isolation, firewall rules, and public exposure detection

**Domain:** `networking`

<hr />

### Checks (10)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#ANTI-NET-001">ANTI-NET-001</a></td><td>Public network access is enabled — disable public access and use private endpoints. This applies to ALL environments including POC.</td></tr>
<tr><td><a href="#ANTI-NET-002">ANTI-NET-002</a></td><td>Overly permissive network rule detected (0.0.0.0/0) — use specific IP ranges or service tags instead.</td></tr>
<tr><td><a href="#ANTI-NET-003">ANTI-NET-003</a></td><td>Direct external ingress detected — consider using API Management or Front Door as a gateway for production.</td></tr>
<tr><td><a href="#ANTI-NET-004">ANTI-NET-004</a></td><td>VNet integration disabled or missing — enable VNet integration for backend connectivity to private resources.</td></tr>
<tr><td><a href="#ANTI-NET-005">ANTI-NET-005</a></td><td>Empty IP restrictions — configure IP restrictions or use VNet integration to limit access.</td></tr>
<tr><td><a href="#ANTI-NET-006">ANTI-NET-006</a></td><td>Private endpoint references a VNet as its privateLinkServiceId — VNets are not valid Private Link targets. ARM will reject this with HTTP 400.</td></tr>
<tr><td><a href="#ANTI-NET-007">ANTI-NET-007</a></td><td>VNet/NSG diagnostic settings must use category = "AllMetrics" only — log categories are not supported and cause ARM errors.</td></tr>
<tr><td><a href="#ANTI-NET-008">ANTI-NET-008</a></td><td>NSGs do NOT support diagnostic settings — remove the diagnostic settings resource entirely.</td></tr>
<tr><td><a href="#ANTI-NET-009">ANTI-NET-009</a></td><td>Oversized address space detected — use /22 to /24 for POC subnets, /20 to /22 for VNets.</td></tr>
<tr><td><a href="#ANTI-NET-010">ANTI-NET-010</a></td><td>NSG rule uses wildcard (*) for source or destination — use specific IP ranges, CIDR blocks, or service tags.</td></tr>
</tbody>
</table>

<hr />

## ANTI-NET-001
Public network access is enabled — disable public access and use private endpoints. This applies to ALL environments including POC.

**Rationale:** Public network access exposes service data planes to internet-based attacks; all PaaS services should disable public access and use private endpoints.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Storage/storageAccounts</li><li>Microsoft.Sql/servers</li><li>Microsoft.DocumentDB/databaseAccounts</li><li>Microsoft.KeyVault/vaults</li><li>Microsoft.Cache/redis</li><li>Microsoft.ServiceBus/namespaces</li><li>Microsoft.EventHub/namespaces</li><li>Microsoft.Search/searchServices</li><li>Microsoft.CognitiveServices/accounts</li><li>Microsoft.ContainerRegistry/registries</li><li>Microsoft.OperationalInsights/workspaces</li><li>Microsoft.Insights/components</li></ul></td><td><ul><li>'public_network_access_enabled = true'</li><li>'public_network_access = "enabled"'</li><li>'publicnetworkaccess = "enabled"'</li><li>'publicnetworkaccessforingestion = "enabled"'</li><li>'publicnetworkaccessforquery = "enabled"'</li></ul></td><td><ul><li>'publicNetworkAccess = "Disabled"'</li><li>'public_network_access_enabled = false'</li><li>'publicNetworkAccessForIngestion = "Disabled"'</li><li>'publicNetworkAccessForQuery = "Disabled"'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-NET-002
Overly permissive network rule detected (0.0.0.0/0) — use specific IP ranges or service tags instead.

**Rationale:** Allowing all internet traffic (0.0.0.0/0) in NSG or firewall rules defeats network segmentation and exposes resources to attack.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Network/networkSecurityGroups</li><li>Microsoft.Network/azureFirewalls</li></ul></td><td><ul><li>'0.0.0.0/0'</li><li>'0.0.0.0-255.255.255.255'</li></ul></td><td></td></tr>
</tbody>
</table>

<hr />

## ANTI-NET-003
Direct external ingress detected — consider using API Management or Front Door as a gateway for production.

**Rationale:** Direct external ingress bypasses WAF, rate limiting, and centralized authentication that API Management or Front Door provides.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.App/containerApps</li><li>Microsoft.Web/sites</li></ul></td><td><ul><li>'ingress_type = "external"'</li><li>'external_enabled = true'</li><li>'external = true'</li></ul></td><td></td></tr>
</tbody>
</table>

<hr />

## ANTI-NET-004
VNet integration disabled or missing — enable VNet integration for backend connectivity to private resources.

**Rationale:** Without VNet integration, compute resources cannot access private endpoints or backend services on private networks.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Web/sites</li><li>Microsoft.App/managedEnvironments</li></ul></td><td><ul><li>'vnet_route_all_enabled = false'</li><li>'virtual_network_subnet_id = null'</li></ul></td><td></td></tr>
</tbody>
</table>

<hr />

## ANTI-NET-005
Empty IP restrictions — configure IP restrictions or use VNet integration to limit access.

**Rationale:** Empty IP restrictions allow all internet traffic to reach the app directly, bypassing network controls.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Web/sites</li></ul></td><td><ul><li>'ip_restriction = []'</li><li>'scm_ip_restriction = []'</li></ul></td><td></td></tr>
</tbody>
</table>

<hr />

## ANTI-NET-006
Private endpoint references a VNet as its privateLinkServiceId — VNets are not valid Private Link targets. ARM will reject this with HTTP 400.

**Rationale:** Private endpoints connect to specific Azure PaaS services, not VNets. ARM will reject this with HTTP 400.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Network/privateEndpoints</li></ul></td><td><ul><li>'privateLinkServiceId = azapi_resource.vnet'</li><li>'privateLinkServiceId = azapi_resource.virtual_network'</li><li>'private_link_service_id = azurerm_virtual_network'</li></ul></td><td><ul><li>'# Private endpoints target specific PaaS services (e.g., Microsoft.Sql/servers), not VNets'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-NET-007
VNet/NSG diagnostic settings must use category = "AllMetrics" only — log categories are not supported and cause ARM errors.

**Rationale:** VNets and NSGs do not support log category groups. Using categoryGroup = "allLogs" causes ARM HTTP 400 validation errors.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Network/virtualNetworks</li><li>Microsoft.Network/networkSecurityGroups</li></ul></td><td><ul><li>'diag_vnet'</li><li>'diag_nsg'</li><li>'diagnostics_vnet'</li><li>'diagnostics_nsg'</li></ul></td><td><ul><li>'category = "AllMetrics"'</li><li>'# VNets and NSGs only support AllMetrics, not log categories'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-NET-008
NSGs do NOT support diagnostic settings — remove the diagnostic settings resource entirely.

**Rationale:** NSGs do not support diagnostic settings at all (no logs, no metrics). The ARM API will reject with HTTP 400.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Network/networkSecurityGroups</li></ul></td><td><ul><li>'nsg_pe_diag'</li><li>'nsg_aca_diag'</li><li>'nsg_diag'</li></ul></td><td><ul><li>'# NSGs do NOT support diagnostic settings — no log or metric categories'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-NET-009
Oversized address space detected — use /22 to /24 for POC subnets, /20 to /22 for VNets.

**Rationale:** A /16 allocates 65,536 IPs and a /8 allocates 16 million — wildly excessive for POC workloads that typically need fewer than 1,000 addresses.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Network/virtualNetworks</li></ul></td><td><ul><li>'/8"'</li><li>'/16"'</li><li>'10.0.0.0/8'</li><li>'10.0.0.0/16'</li><li>'172.16.0.0/12'</li></ul></td><td><ul><li>'addressPrefix = "10.0.0.0/22"'</li><li>'# Use /22-/24 for subnets, /20-/22 for VNets in POC'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-NET-010
NSG rule uses wildcard (*) for source or destination — use specific IP ranges, CIDR blocks, or service tags.

**Rationale:** Wildcard rules negate the purpose of NSGs and allow any traffic through, creating an open network.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Network/networkSecurityGroups</li></ul></td><td><ul><li>'sourceAddressPrefix = "*"'</li><li>'destinationAddressPrefix = "*"'</li><li>'source_address_prefix = "*"'</li><li>'destination_address_prefix = "*"'</li></ul></td><td><ul><li>'sourceAddressPrefix = "10.0.0.0/22"'</li><li>'sourceAddressPrefix = "VirtualNetwork"'</li><li>'# Use CIDR blocks or service tags instead of wildcards'</li></ul></td></tr>
</tbody>
</table>

<hr />
