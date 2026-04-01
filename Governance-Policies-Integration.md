# Integration Pattern Policies

**6 services, 26 rules**

---

## Api Patterns

**File**: `api-patterns.policy.yaml`
**Services**: api-management, app-service, container-apps, functions

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| API-001 | required | Implement API versioning using URL path segments in APIM with version sets |
| API-002 | required | Configure OAuth 2.0 / JWT validation in APIM inbound policies for all API endpoints |
| API-003 | required | Configure request and response validation policies in APIM to enforce API contracts |
| API-004 | recommended | Integrate OpenAPI specification with APIM for auto-generated documentation and developer portal |

**API-001 Prohibitions:**
- NEVER deploy APIs without versioning — unversioned APIs cannot evolve without breaking consumers
- NEVER remove an API version without a sunset period and migration guide
- NEVER mix versioning schemes within the same API — pick one (Segment, Header, or Query) and be consistent
- NEVER use date-based versions (2024-01-01) for REST APIs — use semantic versions (v1, v2)

**API-002 Prohibitions:**
- NEVER deploy APIs without authentication — unauthenticated APIs allow unrestricted access
- NEVER validate JWTs without checking audience (aud) and issuer (iss) claims
- NEVER accept tokens without expiration (require-expiration-time must be true)
- NEVER accept unsigned tokens (require-signed-tokens must be true)
- NEVER hardcode client secrets in APIM policies — use named values backed by Key Vault
- NEVER trust JWT claims without server-side validation — client-provided claims are untrustworthy

**API-003 Prohibitions:**
- NEVER skip request validation — malformed input causes unpredictable backend behavior
- NEVER allow additional properties in request validation unless the schema explicitly permits it
- NEVER expose internal error details (stack traces, SQL errors) in validation error responses
- NEVER set max-size to unlimited — always cap request body size to prevent abuse
- NEVER block on response validation in production (use action='ignore') — outbound validation should log, not reject

**API-004 Prohibitions:**
- NEVER deploy APIs without an OpenAPI specification — undocumented APIs are unusable by consumers
- NEVER use 'swagger' format for new APIs — use 'openapi+json' (OpenAPI 3.0+)
- NEVER expose the developer portal without authentication — configure Entra ID or other IdP
- NEVER publish APIs to products without rate limiting policies

### Anti-Patterns

- **Don't**: Do not deploy APIs without versioning
  **Instead**: Use APIM API version sets with URL segment versioning (v1, v2)
- **Don't**: Do not deploy APIs without authentication
  **Instead**: Configure validate-jwt policy with Entra ID OpenID Connect discovery
- **Don't**: Do not skip request validation
  **Instead**: Use validate-content and validate-parameters policies with OpenAPI schema enforcement
- **Don't**: Do not expose internal error details in API responses
  **Instead**: Use on-error policy to return RFC 9457 Problem Details format

### References

- [APIM API versioning](https://learn.microsoft.com/azure/api-management/api-management-versions)
- [APIM JWT validation](https://learn.microsoft.com/azure/api-management/validate-jwt-policy)
- [APIM content validation](https://learn.microsoft.com/azure/api-management/validate-content-policy)
- [APIM OpenAPI import](https://learn.microsoft.com/azure/api-management/import-api-from-oas)
- [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457)

---

## Apim To Container Apps

**File**: `apim-to-container-apps.policy.yaml`
**Services**: api-management, container-apps

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| INT-001 | required | Route all external API traffic through API Management |
| INT-002 | required | Use APIM managed identity to authenticate to Container Apps |
| INT-003 | recommended | Set Container App ingress to internal-only when fronted by APIM |
| INT-004 | recommended | Configure APIM caching policies for read-heavy endpoints |

### Anti-Patterns

- **Don't**: Do not expose Container App endpoints directly to the internet
  **Instead**: Use APIM as the gateway; set Container App ingress to internal

### References

- [APIM with Container Apps](https://learn.microsoft.com/azure/api-management/integrate-container-app)

---

## Data Pipeline

**File**: `data-pipeline.policy.yaml`
**Services**: data-factory, synapse-workspace, databricks, storage-account, azure-sql

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| DP-INT-001 | required | Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials |
| DP-INT-002 | required | Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints |
| DP-INT-003 | required | Configure Databricks workspace with Key Vault-backed secret scope for secure credential access |
| DP-INT-004 | required | Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+ |

**DP-INT-001 Prohibitions:**
- NEVER store credentials (passwords, connection strings, SAS tokens) in ADF linked service definitions — use managed identity or Key Vault references
- NEVER use the default Azure IR without managed VNet — data flows over public internet
- NEVER grant Key Vault Administrator to ADF — use least-privilege Secrets User role (4633458b)
- NEVER use self-hosted IR when managed VNet IR with managed private endpoints is sufficient

**DP-INT-002 Prohibitions:**
- NEVER use storage account keys for Synapse data lake access — use managed identity with Storage Blob Data Contributor
- NEVER use a storage account without isHnsEnabled for Synapse default data lake — it requires ADLS Gen2
- NEVER skip managed private endpoints for data lake access when Synapse managed VNet is enabled
- NEVER use public endpoints for data movement between Synapse and storage

**DP-INT-003 Prohibitions:**
- NEVER use Databricks-managed secret scopes for production — they lack Key Vault audit trail and centralized rotation
- NEVER store secrets in Databricks notebooks or cluster init scripts
- NEVER grant Key Vault Administrator role to Databricks — use Secrets User (read-only)
- NEVER use access policy-based Key Vault for Databricks secret scopes — use RBAC authorization

**DP-INT-004 Prohibitions:**
- NEVER use public endpoints for data movement between pipeline services — use private endpoints or managed private endpoints
- NEVER allow TLS versions below 1.2 on any service in the data pipeline
- NEVER set supportsHttpsTrafficOnly to false on storage accounts — HTTP allows unencrypted data transfer
- NEVER use SQL authentication (passwords) for pipeline connections — use Entra-only authentication
- NEVER set publicNetworkAccess to Enabled on data pipeline services

### Anti-Patterns

- **Don't**: Do not store credentials in Data Factory or Synapse linked service definitions
  **Instead**: Use managed identity with RBAC roles or Key Vault references for all data source connections
- **Don't**: Do not use public endpoints for data movement between services
  **Instead**: Use managed private endpoints (ADF/Synapse) or private endpoints with private DNS zones
- **Don't**: Do not use Databricks-managed secret scopes in production
  **Instead**: Use Key Vault-backed secret scopes with RBAC authorization and audit logging

### References

- [Data Factory managed private endpoints](https://learn.microsoft.com/azure/data-factory/managed-virtual-network-private-endpoint)
- [Synapse managed private endpoints](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-private-endpoints)
- [Databricks Key Vault-backed secret scopes](https://learn.microsoft.com/azure/databricks/security/secrets/secret-scopes)
- [Data Factory identity-based authentication](https://learn.microsoft.com/azure/data-factory/connector-azure-blob-storage#managed-identity)

---

## Event Driven

**File**: `event-driven.policy.yaml`
**Services**: event-grid, service-bus, event-hubs, functions, container-apps, stream-analytics

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| ED-001 | required | Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery |
| ED-002 | required | Wire Service Bus triggers to Function App or Container App using managed identity connections |
| ED-003 | required | Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines |
| ED-004 | required | Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid |
| ED-005 | required | Implement poison message handling patterns for failed message processing |

**ED-001 Prohibitions:**
- NEVER create Event Grid subscriptions without a deadLetterDestination — undeliverable events are silently lost
- NEVER use connection strings for Event Grid delivery — use deliveryWithResourceIdentity with managed identity
- NEVER set maxDeliveryAttempts to 1 — transient failures will immediately dead-letter events
- NEVER hardcode webhook URLs with embedded credentials or SAS tokens

**ED-002 Prohibitions:**
- NEVER use connection strings for Service Bus triggers — use __fullyQualifiedNamespace with managed identity
- NEVER set lockDuration shorter than expected processing time — messages will be abandoned and redelivered
- NEVER disable deadLetteringOnMessageExpiration — expired messages will be silently lost
- NEVER share a single queue between multiple unrelated consumers — use topics with subscriptions instead

**ED-003 Prohibitions:**
- NEVER use connection strings for Stream Analytics inputs or outputs — use authenticationMode: Msi
- NEVER use the $Default consumer group for Stream Analytics — create a dedicated consumer group
- NEVER set outputErrorPolicy to Drop in production — use Stop to surface data issues
- NEVER skip eventsOutOfOrderPolicy — unordered events corrupt aggregation results

**ED-004 Prohibitions:**
- NEVER disable deadLetteringOnMessageExpiration — expired messages are silently discarded
- NEVER set maxDeliveryCount below 3 — transient failures will prematurely dead-letter messages
- NEVER skip dead-letter configuration on Event Grid subscriptions — undeliverable events are lost permanently
- NEVER grant public access to dead-letter storage containers

**ED-005 Prohibitions:**
- NEVER process events or messages without idempotency — at-least-once delivery means duplicates are expected
- NEVER ignore dead-letter queues — they contain messages that need investigation and potential replay
- NEVER set maxDeliveryCount to maximum (2147483647) — poison messages will retry indefinitely and block processing
- NEVER process poison messages in the same pipeline as normal messages — use a separate handler

### Anti-Patterns

- **Don't**: Do not use connection strings for event source authentication
  **Instead**: Use managed identity with RBAC role assignments for all event source connections
- **Don't**: Do not skip dead-letter configuration on any event subscription or queue
  **Instead**: Always configure dead-letter storage for Event Grid and ensure deadLetteringOnMessageExpiration for Service Bus
- **Don't**: Do not process events without idempotency checks
  **Instead**: Use message deduplication (requiresDuplicateDetection) and implement idempotent event handlers

### References

- [Event Grid dead-letter and retry](https://learn.microsoft.com/azure/event-grid/delivery-and-retry)
- [Service Bus dead-letter queues](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-dead-letter-queues)
- [Azure Functions Service Bus trigger](https://learn.microsoft.com/azure/azure-functions/functions-bindings-service-bus-trigger)
- [Stream Analytics with Event Hubs](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-define-inputs)
- [Event Grid managed identity delivery](https://learn.microsoft.com/azure/event-grid/managed-service-identity)

---

## Frontend Backend

**File**: `frontend-backend.policy.yaml`
**Services**: static-web-apps, app-service, container-apps, front-door

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| FB-001 | required | Configure Static Web App with linked backend API for managed API routing and authentication passthrough |
| FB-002 | required | Configure CORS with explicit allowed origins on all API backends serving browser-based frontends |
| FB-003 | required | Configure Azure Front Door or CDN with origin groups for frontend + API backend routing |
| FB-004 | required | Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID |

**FB-001 Prohibitions:**
- NEVER use SWA Free tier with linked backends — Standard SKU is required
- NEVER hardcode backend URLs in frontend JavaScript — use SWA linked backend for automatic /api/* routing
- NEVER expose API backend directly to the internet when SWA linked backend is configured — use SWA as the entry point
- NEVER store API keys or secrets in staticwebapp.config.json — use linked backend auth passthrough

**FB-002 Prohibitions:**
- NEVER use wildcard (*) for allowedOrigins in production — enumerate specific frontend origins
- NEVER set supportCredentials/allowCredentials to true with wildcard origins — browsers reject this
- NEVER serve APIs without CORS restrictions when they are consumed by browser-based frontends
- NEVER expose Set-Cookie or Authorization in exposeHeaders
- NEVER omit maxAge/preflight-result-max-age — every request will trigger a preflight OPTIONS call

**FB-003 Prohibitions:**
- NEVER expose backend APIs directly without Front Door or CDN in front — backends must not be the public entry point
- NEVER enable caching on API routes (/api/*) — API responses contain dynamic, user-specific data
- NEVER skip health probes on origin groups — unhealthy origins will receive traffic
- NEVER use HTTP for origin connections — set forwardingProtocol to HttpsOnly
- NEVER deploy Front Door without WAF security policy association

**FB-004 Prohibitions:**
- NEVER deploy frontend+backend applications without authentication — unauthenticated APIs allow unrestricted access
- NEVER hardcode client secrets in application code or config files — use Key Vault references
- NEVER use Easy Auth v1 (authsettings) — use v2 (authsettingsV2) which supports OpenID Connect
- NEVER set unauthenticatedClientAction to AllowAnonymous on API endpoints that require auth
- NEVER rely on client-side auth alone — always validate tokens server-side or via Easy Auth
- NEVER use default GitHub auth for enterprise SWA applications — configure custom Entra ID provider

### Anti-Patterns

- **Don't**: Do not serve APIs without CORS restrictions from browser-based frontends
  **Instead**: Configure explicit allowed origins matching the frontend domain
- **Don't**: Do not expose backend services directly without CDN or gateway
  **Instead**: Use Front Door or SWA linked backend for frontend-to-API routing
- **Don't**: Do not use default GitHub auth for enterprise applications
  **Instead**: Configure custom Entra ID authentication via Easy Auth or MSAL

### References

- [Static Web Apps linked backends](https://learn.microsoft.com/azure/static-web-apps/apis-container-apps)
- [Front Door origin groups](https://learn.microsoft.com/azure/frontdoor/origin)
- [App Service Easy Auth](https://learn.microsoft.com/azure/app-service/overview-authentication-authorization)
- [Static Web Apps custom authentication](https://learn.microsoft.com/azure/static-web-apps/authentication-custom)
- [Container Apps CORS policy](https://learn.microsoft.com/azure/container-apps/cors)

---

## Microservices

**File**: `microservices.policy.yaml`
**Services**: container-apps, app-service, application-insights

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| MS-001 | required | Authenticate service-to-service calls via managed identity and RBAC — never shared keys or hardcoded tokens |
| MS-002 | recommended | Enable Dapr sidecar for service invocation, pub/sub, and state management in Container Apps |
| MS-003 | required | Configure distributed tracing with Application Insights and OpenTelemetry for all microservices |
| MS-004 | required | Configure health checks (liveness and readiness probes) on all Container Apps and App Service instances |
| MS-005 | recommended | Configure circuit breaker and retry patterns using Dapr resiliency policies |

**MS-001 Prohibitions:**
- NEVER hardcode service URLs in container images — pass them as environment variables or use service discovery
- NEVER use shared API keys or tokens for service-to-service auth — use managed identity with DefaultAzureCredential
- NEVER use the same managed identity across all services — use per-service identities for least privilege
- NEVER expose internal services externally (ingress.external: true) unless they serve external traffic

**MS-002 Prohibitions:**
- NEVER use connection strings in Dapr component metadata — use managed identity via azureClientId
- NEVER omit scopes on Dapr components — unscoped components are accessible to all apps in the environment
- NEVER set appPort incorrectly — Dapr cannot route to the application if the port is wrong
- NEVER use Dapr secrets component to store secrets — use Key Vault references in Container Apps secrets array

**MS-003 Prohibitions:**
- NEVER deploy microservices without distributed tracing — cross-service debugging is impossible without it
- NEVER hardcode Application Insights connection strings in images — use Key Vault references or environment variables
- NEVER omit OTEL_SERVICE_NAME — traces without service names are unattributable
- NEVER enable public network access on Application Insights for production — use private endpoints

**MS-004 Prohibitions:**
- NEVER deploy microservices without liveness and readiness probes — unhealthy instances receive traffic and are not restarted
- NEVER use the same path for liveness and readiness probes — liveness checks if the process is alive, readiness checks if it can accept traffic
- NEVER set failureThreshold to 1 on liveness probes — a single failure will immediately restart the container
- NEVER skip startup probes on slow-starting containers — liveness probes will kill them before they are ready

**MS-005 Prohibitions:**
- NEVER make synchronous inter-service calls without timeouts — a hanging downstream service will exhaust caller resources
- NEVER retry non-idempotent operations (POST without idempotency key) — retries may duplicate side effects
- NEVER set circuit breaker threshold too low (< 3) — normal jitter will trip the breaker unnecessarily
- NEVER use linear retry for high-throughput services — use exponential backoff with jitter to prevent thundering herd

### Anti-Patterns

- **Don't**: Do not hardcode service URLs in container images
  **Instead**: Use environment variables, Dapr service invocation, or internal DNS for service discovery
- **Don't**: Do not skip health probes on any microservice
  **Instead**: Configure startup, liveness, and readiness probes with appropriate thresholds
- **Don't**: Do not use synchronous calls without circuit breakers
  **Instead**: Configure Dapr resiliency policies or application-level circuit breakers with timeouts

### References

- [Container Apps service-to-service communication](https://learn.microsoft.com/azure/container-apps/connect-apps)
- [Container Apps Dapr integration](https://learn.microsoft.com/azure/container-apps/dapr-overview)
- [Container Apps health probes](https://learn.microsoft.com/azure/container-apps/health-probes)
- [Application Insights with Container Apps](https://learn.microsoft.com/azure/container-apps/opentelemetry-agents)
- [Dapr resiliency policies](https://docs.dapr.io/operations/resiliency/policies/)

---
