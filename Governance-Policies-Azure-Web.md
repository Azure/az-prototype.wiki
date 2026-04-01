# Azure Web & App Policies

**7 services, 46 rules**

---

## Api Management

**File**: `api-management.policy.yaml`
**Services**: api-management

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| APIM-001 | required | Deploy API Management with managed identity, VNet integration, and TLS 1.2+ enforcement |
| APIM-002 | required | Use subscription keys or OAuth 2.0 for API authentication — never expose APIs without auth |
| APIM-003 | recommended | Implement rate limiting and quota policies on all API products |
| APIM-004 | recommended | Use managed identity for backend service authentication |
| APIM-005 | recommended | Enable zone redundancy for Premium tier APIM instances |
| APIM-006 | recommended | Enable autoscaling or deploy multiple units to handle traffic spikes |
| APIM-007 | recommended | Use Defender for APIs for threat detection and API security insights |
| APIM-008 | recommended | Implement validate-jwt, validate-content, and validate-headers policies for API security |
| APIM-009 | recommended | Use built-in cache or external Redis-compatible cache for frequently accessed API responses |
| APIM-010 | recommended | Disable the direct management REST API |

**APIM-001 Prohibitions:**
- Never hardcode API keys, certificates, or secrets in APIM policies or named values
- Never enable TLS 1.0, TLS 1.1, or SSL 3.0 on gateway or backend
- Never use Triple DES 168 cipher
- Never set virtualNetworkType to None for production — use Internal or External
- Never store plain-text secrets in named values — use Key Vault references
- Never expose management API endpoint publicly without IP restrictions

### Anti-Patterns

- **Don't**: Do not store secrets as plain-text named values
  **Instead**: Use Key Vault-backed named values with managed identity access
- **Don't**: Do not expose APIs without authentication policies
  **Instead**: Configure subscription key validation or OAuth 2.0 validation in inbound policies
- **Don't**: Do not deploy APIM without VNet integration
  **Instead**: Use Internal or External virtualNetworkType with dedicated subnet

### References

- [API Management security baseline](https://learn.microsoft.com/azure/api-management/security-baseline)
- [API Management VNet integration](https://learn.microsoft.com/azure/api-management/virtual-network-concepts)
- [WAF: API Management service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-api-management)
- [Defender for APIs](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-apis-introduction)
- [API Management autoscaling](https://learn.microsoft.com/azure/api-management/api-management-howto-autoscale)

---

## App Service

**File**: `app-service.policy.yaml`
**Services**: app-service

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| AS-001 | required | Create App Service Plan with appropriate SKU |
| AS-002 | required | Create App Service with HTTPS-only, TLS 1.2, managed identity, VNet integration, and public access disabled |
| AS-003 | required | Deploy into a VNet-integrated subnet for backend connectivity |
| AS-004 | recommended | Use deployment slots for zero-downtime deployments in production |
| AS-005 | recommended | Use App Service Authentication (EasyAuth) or custom middleware for user-facing apps |
| AS-006 | recommended | Enable health check feature on the App Service |
| AS-007 | recommended | Disable ARR affinity for stateless applications |
| AS-008 | recommended | Enable zone redundancy on the App Service Plan for production workloads |
| AS-009 | recommended | Disable remote debugging and basic authentication |
| AS-010 | recommended | Enable auto-heal rules for automatic recovery from unexpected issues |

**AS-002 Prohibitions:**
- NEVER set httpsOnly to false
- NEVER set minTlsVersion below 1.2
- NEVER set ftpsState to AllAllowed — use Disabled
- NEVER set publicNetworkAccess to Enabled
- NEVER store secrets in App Settings as plaintext — use Key Vault references (@Microsoft.KeyVault(SecretUri=...))

**AS-008 Prohibitions:**
- NEVER deploy production workloads on non-zone-redundant plans when the region supports availability zones

**AS-009 Prohibitions:**
- NEVER enable remote debugging in production
- NEVER enable basic authentication (FTP or SCM) in production

### Anti-Patterns

- **Don't**: Do not set httpsOnly = false or omit HTTPS enforcement
  **Instead**: Always set httpsOnly = true on App Service
- **Don't**: Do not store secrets in App Settings as plaintext
  **Instead**: Use Key Vault references (@Microsoft.KeyVault(SecretUri=...))
- **Don't**: Do not enable FTP/FTPS access
  **Instead**: Set ftpsState to Disabled

### References

- [App Service security best practices](https://learn.microsoft.com/azure/app-service/overview-security)
- [App Service VNet integration](https://learn.microsoft.com/azure/app-service/overview-vnet-integration)
- [App Service private endpoints](https://learn.microsoft.com/azure/app-service/networking/private-endpoint)
- [WAF: App Service Web Apps service guide](https://learn.microsoft.com/azure/well-architected/service-guides/app-service-web-apps)
- [App Service health check](https://learn.microsoft.com/azure/app-service/monitor-instances-health-check)
- [App Service auto-heal](https://learn.microsoft.com/azure/app-service/overview-diagnostics#auto-healing)

---

## Container Apps

**File**: `container-apps.policy.yaml`
**Services**: container-apps

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| CA-001 | required | Create Container Apps Environment with VNet integration and Log Analytics |
| CA-002 | required | Create Container App with user-assigned managed identity, health probes, and Key Vault secret references |
| CA-003 | recommended | Use consumption plan for dev/test, dedicated for production |
| CA-004 | recommended | Set min replicas to 0 for non-critical services in dev |
| CA-005 | recommended | Enable Container Apps system logs and console logs via environment logging |

**CA-002 Prohibitions:**
- NEVER use admin credentials (adminUserEnabled) for ACR access — use managed identity with AcrPull role
- NEVER put secrets directly in environment variables — use Key Vault references via the secrets array with keyVaultUrl
- NEVER deploy Container Apps without health probes — always include liveness and readiness probes
- NEVER use container registry password in registries config — use identity-based auth
- NEVER use identity type 'SystemAssigned' when a user-assigned managed identity stage exists in the plan. Reference the shared identity from the prior stage via remote state.

### Anti-Patterns

- **Don't**: Do not store secrets in environment variables or app settings
  **Instead**: Use Key Vault references with managed identity via the secrets array
- **Don't**: Do not use admin credentials for container registry
  **Instead**: Use managed identity with AcrPull role assignment
- **Don't**: Do not deploy Container Apps without VNet integration
  **Instead**: Always deploy in a VNet-integrated managed environment

### References

- [Container Apps landing zone accelerator](https://learn.microsoft.com/azure/container-apps/landing-zone-accelerator)
- [Container Apps networking](https://learn.microsoft.com/azure/container-apps/networking)
- [Container Apps health probes](https://learn.microsoft.com/azure/container-apps/health-probes)

---

## Container Registry

**File**: `container-registry.policy.yaml`
**Services**: container-registry

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| ACR-001 | required | Create Container Registry with Premium SKU, admin user disabled, and public access disabled. ALWAYS use Premium SKU — it is required for private endpoints, retention policies, and geo-replication. NEVER use Basic or Standard SKU. |
| ACR-002 | required | Use Premium SKU when private endpoints are required |
| ACR-003 | recommended | Enable retention policy for untagged manifests |
| ACR-004 | recommended | Enable diagnostic settings to Log Analytics workspace |

**ACR-001 Prohibitions:**
- NEVER set adminUserEnabled to true — use managed identity with AcrPull/AcrPush roles
- NEVER set publicNetworkAccess to Enabled
- NEVER use Basic or Standard SKU when private endpoints are required — Premium is required for private endpoints
- NEVER use admin credentials in container runtime configuration — use identity-based registry authentication

### Anti-Patterns

- **Don't**: Do not use admin credentials for container registry access
  **Instead**: Use managed identity with AcrPull role for pulling and AcrPush role for pushing
- **Don't**: Do not use Basic or Standard SKU when private endpoints are needed
  **Instead**: Use Premium SKU which supports private link, retention policies, and geo-replication
- **Don't**: Do not store ACR admin password in application configuration
  **Instead**: Use identity-based authentication — no credentials needed

### References

- [Container Registry best practices](https://learn.microsoft.com/azure/container-registry/container-registry-best-practices)
- [Container Registry private link](https://learn.microsoft.com/azure/container-registry/container-registry-private-link)
- [Container Registry authentication](https://learn.microsoft.com/azure/container-registry/container-registry-authentication)

---

## Front Door

**File**: `front-door.policy.yaml`
**Services**: front-door

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| AFD-001 | required | Deploy Azure Front Door Premium with managed identity, WAF policy, and end-to-end TLS |
| AFD-002 | required | Enforce HTTPS-only with TLS 1.2 minimum and redirect HTTP to HTTPS |
| AFD-003 | required | Use private link origins for backend connectivity (Premium SKU) |
| AFD-004 | recommended | Configure caching rules with appropriate TTLs per content type |

**AFD-001 Prohibitions:**
- Never deploy Front Door without a WAF policy association
- Never use Standard SKU when private link origins are required — use Premium
- Never allow HTTP-only origins — enforce HTTPS for all origin connections
- Never skip health probes on origin groups
- Never use wildcard domains without explicit WAF rules

### Anti-Patterns

- **Don't**: Do not deploy Front Door without WAF policy
  **Instead**: Always associate a WAF policy with all Front Door endpoints
- **Don't**: Do not use HTTP for origin connections
  **Instead**: Set originHostHeader and enforce HTTPS with TLS 1.2 minimum for all origins

### References

- [Azure Front Door documentation](https://learn.microsoft.com/azure/frontdoor/front-door-overview)
- [Front Door WAF policy](https://learn.microsoft.com/azure/web-application-firewall/afds/afds-overview)

---

## Functions

**File**: `functions.policy.yaml`
**Services**: functions

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| FN-001 | required | Create Azure Functions app with HTTPS-only, TLS 1.2, managed identity, and Key Vault references |
| FN-002 | required | C# Azure Functions must use the isolated worker model (not in-process) |
| FN-003 | recommended | Use Consumption plan for event-driven, variable workloads; Premium for VNet or sustained load |
| FN-004 | recommended | Enable Application Insights for function monitoring and distributed tracing |
| FN-005 | recommended | Use durable functions or Service Bus for long-running orchestrations |
| FN-006 | recommended | Use Premium plan (EP1+) or Flex Consumption when VNet integration is required |
| FN-007 | recommended | Enable availability zone support for critical function apps |
| FN-008 | recommended | Configure automatic retries for transient errors on function triggers |
| FN-009 | recommended | Enable diagnostic settings to Log Analytics workspace |

**FN-001 Prohibitions:**
- NEVER set httpsOnly to false
- NEVER set minTlsVersion below 1.2
- NEVER store secrets directly in appSettings — use Key Vault references (@Microsoft.KeyVault(SecretUri=...))
- NEVER use AzureWebJobsStorage with a connection string — use identity-based connection with AzureWebJobsStorage__accountName
- NEVER set ftpsState to AllAllowed — use Disabled

**FN-002 Prohibitions:**
- NEVER use FUNCTIONS_WORKER_RUNTIME=dotnet (in-process) — use FUNCTIONS_WORKER_RUNTIME=dotnet-isolated
- NEVER reference Microsoft.NET.Sdk.Functions — use Microsoft.Azure.Functions.Worker.Sdk

**FN-006 Prohibitions:**
- NEVER use Consumption plan when VNet integration or private endpoints are required

### Anti-Patterns

- **Don't**: Do not store connection strings in Function App Settings as plaintext
  **Instead**: Use Key Vault references: @Microsoft.KeyVault(SecretUri=...)
- **Don't**: Do not use Consumption plan when VNet integration is required
  **Instead**: Use Premium plan (EP1+) or App Service plan for VNet-integrated functions
- **Don't**: Do not use in-process model for C# functions
  **Instead**: Use isolated worker model with Microsoft.Azure.Functions.Worker.Sdk

### References

- [Azure Functions security](https://learn.microsoft.com/azure/azure-functions/security-concepts)
- [Functions networking options](https://learn.microsoft.com/azure/azure-functions/functions-networking-options)
- [Functions isolated worker model](https://learn.microsoft.com/azure/azure-functions/dotnet-isolated-process-guide)
- [WAF: Azure Functions service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-functions)
- [Functions error handling and retries](https://learn.microsoft.com/azure/azure-functions/functions-bindings-error-pages)
- [Functions reliability](https://learn.microsoft.com/azure/reliability/reliability-functions)

---

## Static Web Apps

**File**: `static-web-apps.policy.yaml`
**Services**: static-web-apps

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| SWA-001 | required | Deploy Azure Static Web Apps with Standard SKU, managed identity, and enterprise-grade auth |
| SWA-002 | required | Configure custom authentication with identity providers in staticwebapp.config.json |
| SWA-003 | recommended | Enable enterprise-grade CDN for global content distribution |
| SWA-004 | recommended | Configure custom domain with managed SSL certificate |

**SWA-001 Prohibitions:**
- Never hardcode API keys or connection strings in staticwebapp.config.json
- Never use Free SKU in production — it lacks private endpoints, custom auth, and SLA
- Never embed secrets in application settings without Key Vault references
- Never disable stagingEnvironmentPolicy — staging environments enable safe preview deployments

### Anti-Patterns

- **Don't**: Do not use Free tier for production workloads
  **Instead**: Use Standard SKU which provides SLA, private endpoints, and enterprise features
- **Don't**: Do not rely on default GitHub auth for enterprise applications
  **Instead**: Configure custom authentication with Microsoft Entra ID in staticwebapp.config.json

### References

- [Azure Static Web Apps documentation](https://learn.microsoft.com/azure/static-web-apps/overview)
- [Static Web Apps authentication](https://learn.microsoft.com/azure/static-web-apps/authentication-authorization)

---
