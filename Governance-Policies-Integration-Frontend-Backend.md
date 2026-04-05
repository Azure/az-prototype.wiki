# Frontend Backend
Governance policies for Frontend Backend

**Domain:** `integration`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>SWA with linked Container App backend</td><td>Static Web App routing /api/* to Container App via linked backend with auth passthrough</td></tr>
<tr><td>Front Door with split frontend/API routing</td><td>Front Door with separate origin groups for SWA frontend (cached) and API backend (uncached, private link)</td></tr>
<tr><td>Easy Auth with Entra ID</td><td>Platform-level authentication via Easy Auth v2 with Entra ID OpenID Connect provider</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not serve APIs without CORS restrictions from browser-based frontends</td><td>Configure explicit allowed origins matching the frontend domain</td></tr>
<tr><td>Do not expose backend services directly without CDN or gateway</td><td>Use Front Door or SWA linked backend for frontend-to-API routing</td></tr>
<tr><td>Do not use default GitHub auth for enterprise applications</td><td>Configure custom Entra ID authentication via Easy Auth or MSAL</td></tr>
</tbody>
</table>

### References

- [Static Web Apps linked backends](https://learn.microsoft.com/azure/static-web-apps/apis-container-apps)
- [Front Door origin groups](https://learn.microsoft.com/azure/frontdoor/origin)
- [App Service Easy Auth](https://learn.microsoft.com/azure/app-service/overview-authentication-authorization)
- [Static Web Apps custom authentication](https://learn.microsoft.com/azure/static-web-apps/authentication-custom)
- [Container Apps CORS policy](https://learn.microsoft.com/azure/container-apps/cors)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#CC-INT-FB-001">CC-INT-FB-001</a></td><td>Required</td><td>Configure Static Web App with linked backend API for managed API routing and authentication passthrough</td></tr>
<tr><td><a href="#CC-INT-FB-002">CC-INT-FB-002</a></td><td>Required</td><td>Configure CORS with explicit allowed origins on all API backends serving browser-based frontends</td></tr>
<tr><td><a href="#CC-INT-FB-003">CC-INT-FB-003</a></td><td>Required</td><td>Configure Azure Front Door or CDN with origin groups for frontend + API backend routing</td></tr>
<tr><td><a href="#CC-INT-FB-004">CC-INT-FB-004</a></td><td>Required</td><td>Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID</td></tr>
</tbody>
</table>

<hr />

## CC-INT-FB-001
Configure Static Web App with linked backend API for managed API routing and authentication passthrough

**Severity:** Required  
**Rationale:** Linked backends provide managed routing from SWA to API backends; authentication context is automatically forwarded  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/staticSites
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Network/frontDoors

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Web/staticSites/linkedBackends</td><td>api-backend</td><td>Linked backend routing /api/* requests from SWA to Container App or Functions</td></tr>
<tr><td>Microsoft.ManagedIdentity/userAssignedIdentities</td><td>id-api</td><td>User-assigned managed identity for the API backend</td></tr>
</tbody>
</table>

<hr />

## CC-INT-FB-002
Configure CORS with explicit allowed origins on all API backends serving browser-based frontends

**Severity:** Required  
**Rationale:** CORS misconfiguration either blocks legitimate frontends or exposes APIs to cross-origin attacks  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/staticSites
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Network/frontDoors

<hr />

## CC-INT-FB-003
Configure Azure Front Door or CDN with origin groups for frontend + API backend routing

**Severity:** Required  
**Rationale:** Front Door provides global load balancing, WAF protection, and edge caching; origin groups separate static and API traffic  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/staticSites
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Network/frontDoors

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Cdn/profiles/originGroups</td><td>og-frontend</td><td>Origin group for static frontend with health probes</td></tr>
<tr><td>Microsoft.Cdn/profiles/afdEndpoints/routes</td><td>route-frontend</td><td>Route for /* to frontend origin group with caching enabled</td></tr>
<tr><td>Microsoft.Cdn/profiles/securityPolicies</td><td>waf-policy</td><td>WAF security policy applied to the Front Door endpoint</td></tr>
</tbody>
</table>

<hr />

## CC-INT-FB-004
Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID

**Severity:** Required  
**Rationale:** Authentication must be enforced at the platform or application level; Easy Auth handles token validation without application code changes  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/staticSites
- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Network/frontDoors

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Web/sites/config</td><td>authsettingsV2</td><td>Easy Auth v2 configuration for App Service with Entra ID provider</td></tr>
<tr><td>Microsoft.Web/staticSites/config</td><td>appsettings</td><td>SWA app settings containing auth client ID and Key Vault-backed client secret</td></tr>
</tbody>
</table>

<hr />
