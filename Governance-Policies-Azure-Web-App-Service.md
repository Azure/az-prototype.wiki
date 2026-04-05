# App Service
Governance policies for App Service

**Domain:** `azure-web`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>App Service with managed identity and VNet</td><td>Complete App Service deployment with HTTPS, TLS 1.2, managed identity, VNet integration, private endpoint, and diagnostics</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not set httpsOnly = false or omit HTTPS enforcement</td><td>Always set httpsOnly = true on App Service</td></tr>
<tr><td>Do not store secrets in App Settings as plaintext</td><td>Use Key Vault references (@Microsoft.KeyVault(SecretUri=...))</td></tr>
<tr><td>Do not enable FTP/FTPS access</td><td>Set ftpsState to Disabled</td></tr>
</tbody>
</table>

### References

- [App Service security best practices](https://learn.microsoft.com/azure/app-service/overview-security)
- [App Service VNet integration](https://learn.microsoft.com/azure/app-service/overview-vnet-integration)
- [App Service private endpoints](https://learn.microsoft.com/azure/app-service/networking/private-endpoint)
- [WAF: App Service Web Apps service guide](https://learn.microsoft.com/azure/well-architected/service-guides/app-service-web-apps)
- [App Service health check](https://learn.microsoft.com/azure/app-service/monitor-instances-health-check)
- [App Service auto-heal](https://learn.microsoft.com/azure/app-service/overview-diagnostics#auto-healing)

<hr />

### Checks (10)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-AS-001">AZ-AS-001</a></td><td>Required</td><td>Create App Service Plan with appropriate SKU</td></tr>
<tr><td><a href="#AZ-AS-002">AZ-AS-002</a></td><td>Required</td><td>Create App Service with HTTPS-only, TLS 1.2, managed identity, VNet integration, and public access disabled</td></tr>
<tr><td><a href="#AZ-AS-003">AZ-AS-003</a></td><td>Required</td><td>Deploy into a VNet-integrated subnet for backend connectivity</td></tr>
<tr><td><a href="#AZ-AS-004">AZ-AS-004</a></td><td>Recommended</td><td>Use deployment slots for zero-downtime deployments in production</td></tr>
<tr><td><a href="#AZ-AS-005">AZ-AS-005</a></td><td>Recommended</td><td>Use App Service Authentication (EasyAuth) or custom middleware for user-facing apps</td></tr>
<tr><td><a href="#AZ-AS-006">AZ-AS-006</a></td><td>Recommended</td><td>Enable health check feature on the App Service</td></tr>
<tr><td><a href="#AZ-AS-007">AZ-AS-007</a></td><td>Recommended</td><td>Disable ARR affinity for stateless applications</td></tr>
<tr><td><a href="#AZ-AS-008">AZ-AS-008</a></td><td>Recommended</td><td>Enable zone redundancy on the App Service Plan for production workloads</td></tr>
<tr><td><a href="#AZ-AS-009">AZ-AS-009</a></td><td>Recommended</td><td>Disable remote debugging and basic authentication</td></tr>
<tr><td><a href="#AZ-AS-010">AZ-AS-010</a></td><td>Recommended</td><td>Enable auto-heal rules for automatic recovery from unexpected issues</td></tr>
</tbody>
</table>

<hr />

## AZ-AS-001
Create App Service Plan with appropriate SKU

**Severity:** Required  
**Rationale:** Plan defines compute tier; B1+ required for VNet integration, P1v3+ for production  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-AS-002
Create App Service with HTTPS-only, TLS 1.2, managed identity, VNet integration, and public access disabled

**Severity:** Required  
**Rationale:** Baseline security configuration prevents cleartext transmission, enables identity-based access, and restricts network exposure  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/sites

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-app-service</td><td>Private endpoint for App Service — required when publicNetworkAccess is Disabled</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.azurewebsites.net</td><td>Private DNS zone for App Service private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-app-service</td><td>Diagnostic settings for App Service to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-AS-003
Deploy into a VNet-integrated subnet for backend connectivity

**Severity:** Required  
**Rationale:** Enables private access to databases, Key Vault, and other PaaS services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-AS-004
Use deployment slots for zero-downtime deployments in production

**Severity:** Recommended  
**Rationale:** Slot swaps are atomic and support rollback  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-AS-005
Use App Service Authentication (EasyAuth) or custom middleware for user-facing apps

**Severity:** Recommended  
**Rationale:** Built-in auth handles token validation without custom code  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-AS-006
Enable health check feature on the App Service

**Severity:** Recommended  
**Rationale:** WAF Reliability: Health checks detect problems early and automatically exclude unhealthy instances from serving requests, improving overall availability  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, monitoring-agent`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-AS-007
Disable ARR affinity for stateless applications

**Severity:** Recommended  
**Rationale:** WAF Reliability: Disabling ARR affinity distributes incoming requests evenly across all available nodes, preventing traffic from overwhelming a single node and enabling horizontal scaling  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-AS-008
Enable zone redundancy on the App Service Plan for production workloads

**Severity:** Recommended  
**Rationale:** WAF Reliability: Zone redundancy distributes instances across availability zones, maintaining application reliability if one zone is unavailable  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-AS-009
Disable remote debugging and basic authentication

**Severity:** Recommended  
**Rationale:** WAF Security: Remote debugging opens inbound ports and basic authentication uses username/password; disabling both reduces the attack surface  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, security-reviewer`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-AS-010
Enable auto-heal rules for automatic recovery from unexpected issues

**Severity:** Recommended  
**Rationale:** WAF Reliability: Auto-heal triggers healing actions when configurable thresholds are breached (request count, slow requests, memory limits), enabling automatic proactive maintenance  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/sites

<hr />
