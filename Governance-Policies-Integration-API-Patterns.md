# API Patterns
Governance policies for Api Patterns

**Domain:** `integration`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Versioned API with APIM version sets</td><td>URL path-segmented API versioning with sunset headers on deprecated versions</td></tr>
<tr><td>JWT-validated API with Entra ID</td><td>APIM inbound JWT validation using Entra ID OpenID Connect discovery</td></tr>
<tr><td>OpenAPI-driven API with request validation</td><td>API imported from OpenAPI spec with inbound content and parameter validation</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy APIs without versioning</td><td>Use APIM API version sets with URL segment versioning (v1, v2)</td></tr>
<tr><td>Do not deploy APIs without authentication</td><td>Configure validate-jwt policy with Entra ID OpenID Connect discovery</td></tr>
<tr><td>Do not skip request validation</td><td>Use validate-content and validate-parameters policies with OpenAPI schema enforcement</td></tr>
<tr><td>Do not expose internal error details in API responses</td><td>Use on-error policy to return RFC 9457 Problem Details format</td></tr>
</tbody>
</table>

### References

- [APIM API versioning](https://learn.microsoft.com/azure/api-management/api-management-versions)
- [APIM JWT validation](https://learn.microsoft.com/azure/api-management/validate-jwt-policy)
- [APIM content validation](https://learn.microsoft.com/azure/api-management/validate-content-policy)
- [APIM OpenAPI import](https://learn.microsoft.com/azure/api-management/import-api-from-oas)
- [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#CC-INT-API-001">CC-INT-API-001</a></td><td>Required</td><td>Implement API versioning using URL path segments in APIM with version sets</td></tr>
<tr><td><a href="#CC-INT-API-002">CC-INT-API-002</a></td><td>Required</td><td>Configure OAuth 2.0 / JWT validation in APIM inbound policies for all API endpoints</td></tr>
<tr><td><a href="#CC-INT-API-003">CC-INT-API-003</a></td><td>Required</td><td>Configure request and response validation policies in APIM to enforce API contracts</td></tr>
<tr><td><a href="#CC-INT-API-004">CC-INT-API-004</a></td><td>Recommended</td><td>Integrate OpenAPI specification with APIM for auto-generated documentation and developer portal</td></tr>
</tbody>
</table>

<hr />

## CC-INT-API-001
Implement API versioning using URL path segments in APIM with version sets

**Severity:** Required  
**Rationale:** API versioning prevents breaking changes for existing consumers; URL path versioning is the most discoverable approach  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ApiManagement/service
- Microsoft.Web/sites
- Microsoft.App/containerApps

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.ApiManagement/service/apiVersionSets</td><td>api-version-set</td><td>API version set grouping related API versions under a single path</td></tr>
<tr><td>Microsoft.ApiManagement/service/apis/policies</td><td>deprecation-policy</td><td>Outbound policy adding Sunset and Deprecation headers to deprecated API versions</td></tr>
</tbody>
</table>

<hr />

## CC-INT-API-002
Configure OAuth 2.0 / JWT validation in APIM inbound policies for all API endpoints

**Severity:** Required  
**Rationale:** APIs without authentication allow unrestricted access; JWT validation at the gateway prevents unauthorized requests from reaching backends  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ApiManagement/service
- Microsoft.Web/sites
- Microsoft.App/containerApps

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.ApiManagement/service/authorizationServers</td><td>entra-id-oauth</td><td>OAuth 2.0 authorization server for Entra ID integration in developer portal</td></tr>
</tbody>
</table>

<hr />

## CC-INT-API-003
Configure request and response validation policies in APIM to enforce API contracts

**Severity:** Required  
**Rationale:** Request validation prevents malformed input from reaching backends; response validation ensures API contract compliance  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ApiManagement/service
- Microsoft.Web/sites
- Microsoft.App/containerApps

<hr />

## CC-INT-API-004
Integrate OpenAPI specification with APIM for auto-generated documentation and developer portal

**Severity:** Recommended  
**Rationale:** OpenAPI specs provide machine-readable API contracts; APIM developer portal auto-generates interactive documentation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ApiManagement/service
- Microsoft.Web/sites
- Microsoft.App/containerApps

<hr />
