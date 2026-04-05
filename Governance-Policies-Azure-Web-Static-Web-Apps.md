# Static Web Apps
Governance policies for Static Web Apps

**Domain:** `azure-web`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Static Web App with linked backend and custom auth</td><td>Standard SWA with managed identity, linked backend API, and Entra ID authentication</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use Free tier for production workloads</td><td>Use Standard SKU which provides SLA, private endpoints, and enterprise features</td></tr>
<tr><td>Do not rely on default GitHub auth for enterprise applications</td><td>Configure custom authentication with Microsoft Entra ID in staticwebapp.config.json</td></tr>
</tbody>
</table>

### References

- [Azure Static Web Apps documentation](https://learn.microsoft.com/azure/static-web-apps/overview)
- [Static Web Apps authentication](https://learn.microsoft.com/azure/static-web-apps/authentication-authorization)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-SWA-001">AZ-SWA-001</a></td><td>Required</td><td>Deploy Azure Static Web Apps with Standard SKU, managed identity, and enterprise-grade auth</td></tr>
<tr><td><a href="#AZ-SWA-002">AZ-SWA-002</a></td><td>Required</td><td>Configure custom authentication with identity providers in staticwebapp.config.json</td></tr>
<tr><td><a href="#AZ-SWA-003">AZ-SWA-003</a></td><td>Recommended</td><td>Enable enterprise-grade CDN for global content distribution</td></tr>
<tr><td><a href="#AZ-SWA-004">AZ-SWA-004</a></td><td>Recommended</td><td>Configure custom domain with managed SSL certificate</td></tr>
</tbody>
</table>

<hr />

## AZ-SWA-001
Deploy Azure Static Web Apps with Standard SKU, managed identity, and enterprise-grade auth

**Severity:** Required  
**Rationale:** Standard SKU enables custom auth, private endpoints, and enterprise features; managed identity secures backend API connections  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/staticSites

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Web/staticSites/config</td><td>appsettings</td><td>Application settings for backend API configuration — never embed secrets directly</td></tr>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-swa</td><td>Private endpoint for Static Web App (Standard SKU only)</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.azurestaticapps.net</td><td>Private DNS zone for Static Web App private endpoint resolution</td></tr>
<tr><td>Microsoft.Web/staticSites/linkedBackends</td><td>linked-backend</td><td>Linked backend API (e.g., Container Apps, Functions) for managed API routing</td></tr>
</tbody>
</table>

<hr />

## AZ-SWA-002
Configure custom authentication with identity providers in staticwebapp.config.json

**Severity:** Required  
**Rationale:** Default GitHub auth is insufficient for enterprise; custom auth enables Entra ID and other IdPs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/staticSites

<hr />

## AZ-SWA-003
Enable enterprise-grade CDN for global content distribution

**Severity:** Recommended  
**Rationale:** Enterprise CDN provides edge caching, WAF integration, and custom domains with managed certificates  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/staticSites

<hr />

## AZ-SWA-004
Configure custom domain with managed SSL certificate

**Severity:** Recommended  
**Rationale:** Managed certificates auto-renew and eliminate manual certificate management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/staticSites

<hr />
