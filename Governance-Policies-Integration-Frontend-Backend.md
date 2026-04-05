# Frontend Backend
Governance policies for Frontend Backend

**Domain:** `integration`

### Patterns

| Name | Description |
| ---- | ----------- |
| SWA with linked Container App backend | Static Web App routing /api/* to Container App via linked backend with auth passthrough |
| Front Door with split frontend/API routing | Front Door with separate origin groups for SWA frontend (cached) and API backend (uncached, private link) |
| Easy Auth with Entra ID | Platform-level authentication via Easy Auth v2 with Entra ID OpenID Connect provider |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not serve APIs without CORS restrictions from browser-based frontends | Configure explicit allowed origins matching the frontend domain |
| Do not expose backend services directly without CDN or gateway | Use Front Door or SWA linked backend for frontend-to-API routing |
| Do not use default GitHub auth for enterprise applications | Configure custom Entra ID authentication via Easy Auth or MSAL |

### References

- [Static Web Apps linked backends](https://learn.microsoft.com/azure/static-web-apps/apis-container-apps)
- [Front Door origin groups](https://learn.microsoft.com/azure/frontdoor/origin)
- [App Service Easy Auth](https://learn.microsoft.com/azure/app-service/overview-authentication-authorization)
- [Static Web Apps custom authentication](https://learn.microsoft.com/azure/static-web-apps/authentication-custom)
- [Container Apps CORS policy](https://learn.microsoft.com/azure/container-apps/cors)

<hr />

### Checks (16)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[CC-INT-FB-001](#CC-INT-FB-001)</span> | Required | Configure Static Web App with linked backend API for managed API routing and authentication passthrough |
| <span style="text-wrap:nowrap;">[CC-INT-FB-001](#CC-INT-FB-001)</span> | Required | Configure Static Web App with linked backend API for managed API routing and authentication passthrough |
| <span style="text-wrap:nowrap;">[CC-INT-FB-001](#CC-INT-FB-001)</span> | Required | Configure Static Web App with linked backend API for managed API routing and authentication passthrough |
| <span style="text-wrap:nowrap;">[CC-INT-FB-001](#CC-INT-FB-001)</span> | Required | Configure Static Web App with linked backend API for managed API routing and authentication passthrough |
| <span style="text-wrap:nowrap;">[CC-INT-FB-002](#CC-INT-FB-002)</span> | Required | Configure CORS with explicit allowed origins on all API backends serving browser-based frontends |
| <span style="text-wrap:nowrap;">[CC-INT-FB-002](#CC-INT-FB-002)</span> | Required | Configure CORS with explicit allowed origins on all API backends serving browser-based frontends |
| <span style="text-wrap:nowrap;">[CC-INT-FB-002](#CC-INT-FB-002)</span> | Required | Configure CORS with explicit allowed origins on all API backends serving browser-based frontends |
| <span style="text-wrap:nowrap;">[CC-INT-FB-002](#CC-INT-FB-002)</span> | Required | Configure CORS with explicit allowed origins on all API backends serving browser-based frontends |
| <span style="text-wrap:nowrap;">[CC-INT-FB-003](#CC-INT-FB-003)</span> | Required | Configure Azure Front Door or CDN with origin groups for frontend + API backend routing |
| <span style="text-wrap:nowrap;">[CC-INT-FB-003](#CC-INT-FB-003)</span> | Required | Configure Azure Front Door or CDN with origin groups for frontend + API backend routing |
| <span style="text-wrap:nowrap;">[CC-INT-FB-003](#CC-INT-FB-003)</span> | Required | Configure Azure Front Door or CDN with origin groups for frontend + API backend routing |
| <span style="text-wrap:nowrap;">[CC-INT-FB-003](#CC-INT-FB-003)</span> | Required | Configure Azure Front Door or CDN with origin groups for frontend + API backend routing |
| <span style="text-wrap:nowrap;">[CC-INT-FB-004](#CC-INT-FB-004)</span> | Required | Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID |
| <span style="text-wrap:nowrap;">[CC-INT-FB-004](#CC-INT-FB-004)</span> | Required | Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID |
| <span style="text-wrap:nowrap;">[CC-INT-FB-004](#CC-INT-FB-004)</span> | Required | Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID |
| <span style="text-wrap:nowrap;">[CC-INT-FB-004](#CC-INT-FB-004)</span> | Required | Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID |

<hr />

## CC-INT-FB-001
Configure Static Web App with linked backend API for managed API routing and authentication passthrough

**Severity:** Required  
**Rationale:** Linked backends provide managed routing from SWA to API backends; authentication context is automatically forwarded  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/staticSites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Web/staticSites/linkedBackends</span> | <span style="text-wrap:nowrap;">api-backend</span> | Linked backend routing /api/* requests from SWA to Container App or Functions |
| <span style="text-wrap:nowrap;">Microsoft.ManagedIdentity/userAssignedIdentities</span> | <span style="text-wrap:nowrap;">id-api</span> | User-assigned managed identity for the API backend |

<hr />

## CC-INT-FB-001
Configure Static Web App with linked backend API for managed API routing and authentication passthrough

**Severity:** Required  
**Rationale:** Linked backends provide managed routing from SWA to API backends; authentication context is automatically forwarded  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Web/staticSites/linkedBackends</span> | <span style="text-wrap:nowrap;">api-backend</span> | Linked backend routing /api/* requests from SWA to Container App or Functions |
| <span style="text-wrap:nowrap;">Microsoft.ManagedIdentity/userAssignedIdentities</span> | <span style="text-wrap:nowrap;">id-api</span> | User-assigned managed identity for the API backend |

<hr />

## CC-INT-FB-001
Configure Static Web App with linked backend API for managed API routing and authentication passthrough

**Severity:** Required  
**Rationale:** Linked backends provide managed routing from SWA to API backends; authentication context is automatically forwarded  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Web/staticSites/linkedBackends</span> | <span style="text-wrap:nowrap;">api-backend</span> | Linked backend routing /api/* requests from SWA to Container App or Functions |
| <span style="text-wrap:nowrap;">Microsoft.ManagedIdentity/userAssignedIdentities</span> | <span style="text-wrap:nowrap;">id-api</span> | User-assigned managed identity for the API backend |

<hr />

## CC-INT-FB-001
Configure Static Web App with linked backend API for managed API routing and authentication passthrough

**Severity:** Required  
**Rationale:** Linked backends provide managed routing from SWA to API backends; authentication context is automatically forwarded  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Network/frontDoors

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Web/staticSites/linkedBackends</span> | <span style="text-wrap:nowrap;">api-backend</span> | Linked backend routing /api/* requests from SWA to Container App or Functions |
| <span style="text-wrap:nowrap;">Microsoft.ManagedIdentity/userAssignedIdentities</span> | <span style="text-wrap:nowrap;">id-api</span> | User-assigned managed identity for the API backend |

<hr />

## CC-INT-FB-002
Configure CORS with explicit allowed origins on all API backends serving browser-based frontends

**Severity:** Required  
**Rationale:** CORS misconfiguration either blocks legitimate frontends or exposes APIs to cross-origin attacks  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/staticSites

<hr />

## CC-INT-FB-002
Configure CORS with explicit allowed origins on all API backends serving browser-based frontends

**Severity:** Required  
**Rationale:** CORS misconfiguration either blocks legitimate frontends or exposes APIs to cross-origin attacks  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## CC-INT-FB-002
Configure CORS with explicit allowed origins on all API backends serving browser-based frontends

**Severity:** Required  
**Rationale:** CORS misconfiguration either blocks legitimate frontends or exposes APIs to cross-origin attacks  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

<hr />

## CC-INT-FB-002
Configure CORS with explicit allowed origins on all API backends serving browser-based frontends

**Severity:** Required  
**Rationale:** CORS misconfiguration either blocks legitimate frontends or exposes APIs to cross-origin attacks  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Network/frontDoors

<hr />

## CC-INT-FB-003
Configure Azure Front Door or CDN with origin groups for frontend + API backend routing

**Severity:** Required  
**Rationale:** Front Door provides global load balancing, WAF protection, and edge caching; origin groups separate static and API traffic  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/staticSites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/originGroups</span> | <span style="text-wrap:nowrap;">og-frontend</span> | Origin group for static frontend with health probes |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/originGroups</span> | <span style="text-wrap:nowrap;">og-api</span> | Origin group for API backend with /healthz probe |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/afdEndpoints/routes</span> | <span style="text-wrap:nowrap;">route-frontend</span> | Route for /* to frontend origin group with caching enabled |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/afdEndpoints/routes</span> | <span style="text-wrap:nowrap;">route-api</span> | Route for /api/* to API origin group without caching |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-policy</span> | WAF security policy applied to the Front Door endpoint |

<hr />

## CC-INT-FB-003
Configure Azure Front Door or CDN with origin groups for frontend + API backend routing

**Severity:** Required  
**Rationale:** Front Door provides global load balancing, WAF protection, and edge caching; origin groups separate static and API traffic  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/originGroups</span> | <span style="text-wrap:nowrap;">og-frontend</span> | Origin group for static frontend with health probes |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/originGroups</span> | <span style="text-wrap:nowrap;">og-api</span> | Origin group for API backend with /healthz probe |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/afdEndpoints/routes</span> | <span style="text-wrap:nowrap;">route-frontend</span> | Route for /* to frontend origin group with caching enabled |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/afdEndpoints/routes</span> | <span style="text-wrap:nowrap;">route-api</span> | Route for /api/* to API origin group without caching |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-policy</span> | WAF security policy applied to the Front Door endpoint |

<hr />

## CC-INT-FB-003
Configure Azure Front Door or CDN with origin groups for frontend + API backend routing

**Severity:** Required  
**Rationale:** Front Door provides global load balancing, WAF protection, and edge caching; origin groups separate static and API traffic  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/originGroups</span> | <span style="text-wrap:nowrap;">og-frontend</span> | Origin group for static frontend with health probes |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/originGroups</span> | <span style="text-wrap:nowrap;">og-api</span> | Origin group for API backend with /healthz probe |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/afdEndpoints/routes</span> | <span style="text-wrap:nowrap;">route-frontend</span> | Route for /* to frontend origin group with caching enabled |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/afdEndpoints/routes</span> | <span style="text-wrap:nowrap;">route-api</span> | Route for /api/* to API origin group without caching |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-policy</span> | WAF security policy applied to the Front Door endpoint |

<hr />

## CC-INT-FB-003
Configure Azure Front Door or CDN with origin groups for frontend + API backend routing

**Severity:** Required  
**Rationale:** Front Door provides global load balancing, WAF protection, and edge caching; origin groups separate static and API traffic  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Network/frontDoors

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/originGroups</span> | <span style="text-wrap:nowrap;">og-frontend</span> | Origin group for static frontend with health probes |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/originGroups</span> | <span style="text-wrap:nowrap;">og-api</span> | Origin group for API backend with /healthz probe |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/afdEndpoints/routes</span> | <span style="text-wrap:nowrap;">route-frontend</span> | Route for /* to frontend origin group with caching enabled |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/afdEndpoints/routes</span> | <span style="text-wrap:nowrap;">route-api</span> | Route for /api/* to API origin group without caching |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-policy</span> | WAF security policy applied to the Front Door endpoint |

<hr />

## CC-INT-FB-004
Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID

**Severity:** Required  
**Rationale:** Authentication must be enforced at the platform or application level; Easy Auth handles token validation without application code changes  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/staticSites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Web/sites/config</span> | <span style="text-wrap:nowrap;">authsettingsV2</span> | Easy Auth v2 configuration for App Service with Entra ID provider |
| <span style="text-wrap:nowrap;">Microsoft.Web/staticSites/config</span> | <span style="text-wrap:nowrap;">appsettings</span> | SWA app settings containing auth client ID and Key Vault-backed client secret |

<hr />

## CC-INT-FB-004
Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID

**Severity:** Required  
**Rationale:** Authentication must be enforced at the platform or application level; Easy Auth handles token validation without application code changes  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Web/sites/config</span> | <span style="text-wrap:nowrap;">authsettingsV2</span> | Easy Auth v2 configuration for App Service with Entra ID provider |
| <span style="text-wrap:nowrap;">Microsoft.Web/staticSites/config</span> | <span style="text-wrap:nowrap;">appsettings</span> | SWA app settings containing auth client ID and Key Vault-backed client secret |

<hr />

## CC-INT-FB-004
Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID

**Severity:** Required  
**Rationale:** Authentication must be enforced at the platform or application level; Easy Auth handles token validation without application code changes  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Web/sites/config</span> | <span style="text-wrap:nowrap;">authsettingsV2</span> | Easy Auth v2 configuration for App Service with Entra ID provider |
| <span style="text-wrap:nowrap;">Microsoft.Web/staticSites/config</span> | <span style="text-wrap:nowrap;">appsettings</span> | SWA app settings containing auth client ID and Key Vault-backed client secret |

<hr />

## CC-INT-FB-004
Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID

**Severity:** Required  
**Rationale:** Authentication must be enforced at the platform or application level; Easy Auth handles token validation without application code changes  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Network/frontDoors

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Web/sites/config</span> | <span style="text-wrap:nowrap;">authsettingsV2</span> | Easy Auth v2 configuration for App Service with Entra ID provider |
| <span style="text-wrap:nowrap;">Microsoft.Web/staticSites/config</span> | <span style="text-wrap:nowrap;">appsettings</span> | SWA app settings containing auth client ID and Key Vault-backed client secret |

<hr />
