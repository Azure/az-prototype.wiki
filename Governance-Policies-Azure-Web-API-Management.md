# API Management
Governance policies for Api Management

**Domain:** `azure-web`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>APIM with VNet integration and Key Vault</td><td>Internal APIM deployment with VNet injection, TLS enforcement, and Key Vault-backed secrets</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not store secrets as plain-text named values</td><td>Use Key Vault-backed named values with managed identity access</td></tr>
<tr><td>Do not expose APIs without authentication policies</td><td>Configure subscription key validation or OAuth 2.0 validation in inbound policies</td></tr>
<tr><td>Do not deploy APIM without VNet integration</td><td>Use Internal or External virtualNetworkType with dedicated subnet</td></tr>
</tbody>
</table>

### References

- [API Management security baseline](https://learn.microsoft.com/azure/api-management/security-baseline)
- [API Management VNet integration](https://learn.microsoft.com/azure/api-management/virtual-network-concepts)
- [WAF: API Management service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-api-management)
- [Defender for APIs](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-apis-introduction)
- [API Management autoscaling](https://learn.microsoft.com/azure/api-management/api-management-howto-autoscale)

<hr />

### Checks (10)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-APIM-001">AZ-APIM-001</a></td><td>Required</td><td>Deploy API Management with managed identity, VNet integration, and TLS 1.2+ enforcement</td></tr>
<tr><td><a href="#AZ-APIM-002">AZ-APIM-002</a></td><td>Required</td><td>Use subscription keys or OAuth 2.0 for API authentication — never expose APIs without auth</td></tr>
<tr><td><a href="#AZ-APIM-003">AZ-APIM-003</a></td><td>Recommended</td><td>Implement rate limiting and quota policies on all API products</td></tr>
<tr><td><a href="#AZ-APIM-004">AZ-APIM-004</a></td><td>Recommended</td><td>Use managed identity for backend service authentication</td></tr>
<tr><td><a href="#AZ-APIM-005">AZ-APIM-005</a></td><td>Recommended</td><td>Enable zone redundancy for Premium tier APIM instances</td></tr>
<tr><td><a href="#AZ-APIM-006">AZ-APIM-006</a></td><td>Recommended</td><td>Enable autoscaling or deploy multiple units to handle traffic spikes</td></tr>
<tr><td><a href="#AZ-APIM-007">AZ-APIM-007</a></td><td>Recommended</td><td>Use Defender for APIs for threat detection and API security insights</td></tr>
<tr><td><a href="#AZ-APIM-008">AZ-APIM-008</a></td><td>Recommended</td><td>Implement validate-jwt, validate-content, and validate-headers policies for API security</td></tr>
<tr><td><a href="#AZ-APIM-009">AZ-APIM-009</a></td><td>Recommended</td><td>Use built-in cache or external Redis-compatible cache for frequently accessed API responses</td></tr>
<tr><td><a href="#AZ-APIM-010">AZ-APIM-010</a></td><td>Recommended</td><td>Disable the direct management REST API</td></tr>
</tbody>
</table>

<hr />

## AZ-APIM-001
Deploy API Management with managed identity, VNet integration, and TLS 1.2+ enforcement

**Severity:** Required  
**Rationale:** APIM is the gateway for all backend APIs; it must enforce transport security and use managed identity for backend auth  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ApiManagement/service

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-apim</td><td>Private endpoint for APIM management plane access</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.azure-api.net</td><td>Private DNS zone for APIM gateway private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-apim</td><td>Diagnostic settings for gateway logs, request/response logging to Log Analytics</td></tr>
<tr><td>Microsoft.ApiManagement/service/namedValues</td><td>Key Vault named values</td><td>Named values backed by Key Vault secrets — never store secrets as plain text named values</td></tr>
</tbody>
</table>

<hr />

## AZ-APIM-002
Use subscription keys or OAuth 2.0 for API authentication — never expose APIs without auth

**Severity:** Required  
**Rationale:** Unauthenticated APIs allow unrestricted access and abuse  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ApiManagement/service

<hr />

## AZ-APIM-003
Implement rate limiting and quota policies on all API products

**Severity:** Recommended  
**Rationale:** Rate limiting prevents abuse and ensures fair usage across consumers  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ApiManagement/service

<hr />

## AZ-APIM-004
Use managed identity for backend service authentication

**Severity:** Recommended  
**Rationale:** Eliminates credential management between APIM and backend services  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ApiManagement/service

<hr />

## AZ-APIM-005
Enable zone redundancy for Premium tier APIM instances

**Severity:** Recommended  
**Rationale:** WAF Reliability: Zone redundancy ensures resiliency during a datacenter outage within a region; API traffic continues through remaining units in other zones  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.ApiManagement/service

<hr />

## AZ-APIM-006
Enable autoscaling or deploy multiple units to handle traffic spikes

**Severity:** Recommended  
**Rationale:** WAF Reliability/Performance: Sufficient gateway units guarantee resources to meet demand from API clients, preventing failures from insufficient capacity  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.ApiManagement/service

<hr />

## AZ-APIM-007
Use Defender for APIs for threat detection and API security insights

**Severity:** Recommended  
**Rationale:** WAF Security: Defender for APIs provides security insights, recommendations, and threat detection for APIs hosted in APIM  
**Agents:** `cloud-architect, security-reviewer`

### Targets

- Microsoft.ApiManagement/service

<hr />

## AZ-APIM-008
Implement validate-jwt, validate-content, and validate-headers policies for API security

**Severity:** Recommended  
**Rationale:** WAF Security: Delegating security checks to API policies at the gateway reduces nonlegitimate traffic reaching backend services, protecting integrity and availability  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.ApiManagement/service

<hr />

## AZ-APIM-009
Use built-in cache or external Redis-compatible cache for frequently accessed API responses

**Severity:** Recommended  
**Rationale:** WAF Performance/Cost: Caching reduces backend load and response latency; built-in cache avoids the cost of maintaining an external cache  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ApiManagement/service

<hr />

## AZ-APIM-010
Disable the direct management REST API

**Severity:** Recommended  
**Rationale:** WAF Security: The direct management API is a legacy control plane access point that increases the attack surface  
**Agents:** `cloud-architect, security-reviewer`

### Targets

- Microsoft.ApiManagement/service

<hr />
