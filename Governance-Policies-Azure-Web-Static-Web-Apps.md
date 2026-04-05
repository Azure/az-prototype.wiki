# Static Web Apps
Governance policies for Static Web Apps

**Domain:** `azure-web`

### Patterns

| Name | Description |
| ---- | ----------- |
| Static Web App with linked backend and custom auth | Standard SWA with managed identity, linked backend API, and Entra ID authentication |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use Free tier for production workloads | Use Standard SKU which provides SLA, private endpoints, and enterprise features |
| Do not rely on default GitHub auth for enterprise applications | Configure custom authentication with Microsoft Entra ID in staticwebapp.config.json |

### References

- [Azure Static Web Apps documentation](https://learn.microsoft.com/azure/static-web-apps/overview)
- [Static Web Apps authentication](https://learn.microsoft.com/azure/static-web-apps/authentication-authorization)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-SWA-001](#AZ-SWA-001)</span> | Required | Deploy Azure Static Web Apps with Standard SKU, managed identity, and enterprise-grade auth |
| <span style="text-wrap:nowrap;">[AZ-SWA-002](#AZ-SWA-002)</span> | Required | Configure custom authentication with identity providers in staticwebapp.config.json |
| <span style="text-wrap:nowrap;">[AZ-SWA-003](#AZ-SWA-003)</span> | Recommended | Enable enterprise-grade CDN for global content distribution |
| <span style="text-wrap:nowrap;">[AZ-SWA-004](#AZ-SWA-004)</span> | Recommended | Configure custom domain with managed SSL certificate |

<hr />

## AZ-SWA-001
Deploy Azure Static Web Apps with Standard SKU, managed identity, and enterprise-grade auth

**Severity:** Required  
**Rationale:** Standard SKU enables custom auth, private endpoints, and enterprise features; managed identity secures backend API connections  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/staticSites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Web/staticSites/config</span> | <span style="text-wrap:nowrap;">appsettings</span> | Application settings for backend API configuration — never embed secrets directly |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-swa</span> | Private endpoint for Static Web App (Standard SKU only) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.azurestaticapps.net</span> | Private DNS zone for Static Web App private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Web/staticSites/linkedBackends</span> | <span style="text-wrap:nowrap;">linked-backend</span> | Linked backend API (e.g., Container Apps, Functions) for managed API routing |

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
