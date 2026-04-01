# Integration Pattern Policies

**6 services, 26 rules**

---

## Api Patterns

**File**: `api-patterns.policy.yaml`
**Services**: api-management, app-service, container-apps, functions

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| CC-INT-API-001 | **[required]** Implement API versioning using URL path segments in APIM with version sets<br /><br />NEVER: NEVER deploy APIs without versioning — unversioned APIs cannot evolve without breaking consumers<br />NEVER: NEVER remove an API version without a sunset period and migration guide<br />NEVER: NEVER mix versioning schemes within the same API — pick one (Segment, Header, or Query) and be consistent<br />NEVER: NEVER use date-based versions (2024-01-01) for REST APIs — use semantic versions (v1, v2) | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-API-002 | **[required]** Configure OAuth 2.0 / JWT validation in APIM inbound policies for all API endpoints<br /><br />NEVER: NEVER deploy APIs without authentication — unauthenticated APIs allow unrestricted access<br />NEVER: NEVER validate JWTs without checking audience (aud) and issuer (iss) claims<br />NEVER: NEVER accept tokens without expiration (require-expiration-time must be true)<br />NEVER: NEVER accept unsigned tokens (require-signed-tokens must be true)<br />NEVER: NEVER hardcode client secrets in APIM policies — use named values backed by Key Vault<br />NEVER: NEVER trust JWT claims without server-side validation — client-provided claims are untrustworthy | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-API-003 | **[required]** Configure request and response validation policies in APIM to enforce API contracts<br /><br />NEVER: NEVER skip request validation — malformed input causes unpredictable backend behavior<br />NEVER: NEVER allow additional properties in request validation unless the schema explicitly permits it<br />NEVER: NEVER expose internal error details (stack traces, SQL errors) in validation error responses<br />NEVER: NEVER set max-size to unlimited — always cap request body size to prevent abuse<br />NEVER: NEVER block on response validation in production (use action='ignore') — outbound validation should log, not reject | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-API-004 | **[recommended]** Integrate OpenAPI specification with APIM for auto-generated documentation and developer portal<br /><br />NEVER: NEVER deploy APIs without an OpenAPI specification — undocumented APIs are unusable by consumers<br />NEVER: NEVER use 'swagger' format for new APIs — use 'openapi+json' (OpenAPI 3.0+)<br />NEVER: NEVER expose the developer portal without authentication — configure Entra ID or other IdP<br />NEVER: NEVER publish APIs to products without rate limiting policies | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |

### Anti-Patterns

- **Don't**: Do not deploy APIs without versioning
  **Instead**: Use APIM API version sets with URL segment versioning (v1, v2)
- **Don't**: Do not deploy APIs without authentication
  **Instead**: Configure validate-jwt policy with Entra ID OpenID Connect discovery
- **Don't**: Do not skip request validation
  **Instead**: Use validate-content and validate-parameters policies with OpenAPI schema enforcement
- **Don't**: Do not expose internal error details in API responses
  **Instead**: Use on-error policy to return RFC 9457 Problem Details format

<details><summary>References</summary>

- [APIM API versioning](https://learn.microsoft.com/azure/api-management/api-management-versions)
- [APIM JWT validation](https://learn.microsoft.com/azure/api-management/validate-jwt-policy)
- [APIM content validation](https://learn.microsoft.com/azure/api-management/validate-content-policy)
- [APIM OpenAPI import](https://learn.microsoft.com/azure/api-management/import-api-from-oas)
- [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457)

</details>

---

## Apim To Container Apps

**File**: `apim-to-container-apps.policy.yaml`
**Services**: api-management, container-apps

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| CC-INT-APIM-001 | **[required]** Route all external API traffic through API Management | `cloud-architect`, `terraform-agent`, `bicep-agent`, `biz-analyst` |
| CC-INT-APIM-002 | **[required]** Use APIM managed identity to authenticate to Container Apps | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| CC-INT-APIM-003 | **[recommended]** Set Container App ingress to internal-only when fronted by APIM | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| CC-INT-APIM-004 | **[recommended]** Configure APIM caching policies for read-heavy endpoints | `cloud-architect`, `app-developer` |

### Anti-Patterns

- **Don't**: Do not expose Container App endpoints directly to the internet
  **Instead**: Use APIM as the gateway; set Container App ingress to internal

<details><summary>References</summary>

- [APIM with Container Apps](https://learn.microsoft.com/azure/api-management/integrate-container-app)

</details>

---

## Data Pipeline

**File**: `data-pipeline.policy.yaml`
**Services**: data-factory, synapse-workspace, databricks, storage-account, azure-sql

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| CC-INT-DP-001 | **[required]** Configure Data Factory linked services to SQL Database and Storage using managed identity — never stored credentials<br /><br />NEVER: NEVER store credentials (passwords, connection strings, SAS tokens) in ADF linked service definitions — use managed identity or Key Vault references<br />NEVER: NEVER use the default Azure IR without managed VNet — data flows over public internet<br />NEVER: NEVER grant Key Vault Administrator to ADF — use least-privilege Secrets User role (4633458b)<br />NEVER: NEVER use self-hosted IR when managed VNet IR with managed private endpoints is sufficient | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-DP-002 | **[required]** Configure Synapse Workspace with ADLS Gen2 default data lake using managed identity and managed private endpoints<br /><br />NEVER: NEVER use storage account keys for Synapse data lake access — use managed identity with Storage Blob Data Contributor<br />NEVER: NEVER use a storage account without isHnsEnabled for Synapse default data lake — it requires ADLS Gen2<br />NEVER: NEVER skip managed private endpoints for data lake access when Synapse managed VNet is enabled<br />NEVER: NEVER use public endpoints for data movement between Synapse and storage | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| CC-INT-DP-003 | **[required]** Configure Databricks workspace with Key Vault-backed secret scope for secure credential access<br /><br />NEVER: NEVER use Databricks-managed secret scopes for production — they lack Key Vault audit trail and centralized rotation<br />NEVER: NEVER store secrets in Databricks notebooks or cluster init scripts<br />NEVER: NEVER grant Key Vault Administrator role to Databricks — use Secrets User (read-only)<br />NEVER: NEVER use access policy-based Key Vault for Databricks secret scopes — use RBAC authorization | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-DP-004 | **[required]** Enforce encryption in transit for all cross-service data movement using private endpoints and TLS 1.2+<br /><br />NEVER: NEVER use public endpoints for data movement between pipeline services — use private endpoints or managed private endpoints<br />NEVER: NEVER allow TLS versions below 1.2 on any service in the data pipeline<br />NEVER: NEVER set supportsHttpsTrafficOnly to false on storage accounts — HTTP allows unencrypted data transfer<br />NEVER: NEVER use SQL authentication (passwords) for pipeline connections — use Entra-only authentication<br />NEVER: NEVER set publicNetworkAccess to Enabled on data pipeline services | `cloud-architect`, `terraform-agent`, `bicep-agent`, `security-reviewer` |

### Anti-Patterns

- **Don't**: Do not store credentials in Data Factory or Synapse linked service definitions
  **Instead**: Use managed identity with RBAC roles or Key Vault references for all data source connections
- **Don't**: Do not use public endpoints for data movement between services
  **Instead**: Use managed private endpoints (ADF/Synapse) or private endpoints with private DNS zones
- **Don't**: Do not use Databricks-managed secret scopes in production
  **Instead**: Use Key Vault-backed secret scopes with RBAC authorization and audit logging

<details><summary>References</summary>

- [Data Factory managed private endpoints](https://learn.microsoft.com/azure/data-factory/managed-virtual-network-private-endpoint)
- [Synapse managed private endpoints](https://learn.microsoft.com/azure/synapse-analytics/security/synapse-workspace-managed-private-endpoints)
- [Databricks Key Vault-backed secret scopes](https://learn.microsoft.com/azure/databricks/security/secrets/secret-scopes)
- [Data Factory identity-based authentication](https://learn.microsoft.com/azure/data-factory/connector-azure-blob-storage#managed-identity)

</details>

---

## Event Driven

**File**: `event-driven.policy.yaml`
**Services**: event-grid, service-bus, event-hubs, functions, container-apps, stream-analytics

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| CC-INT-ED-001 | **[required]** Wire Event Grid subscriptions to Function App or Container App endpoints with dead-letter storage and managed identity delivery<br /><br />NEVER: NEVER create Event Grid subscriptions without a deadLetterDestination — undeliverable events are silently lost<br />NEVER: NEVER use connection strings for Event Grid delivery — use deliveryWithResourceIdentity with managed identity<br />NEVER: NEVER set maxDeliveryAttempts to 1 — transient failures will immediately dead-letter events<br />NEVER: NEVER hardcode webhook URLs with embedded credentials or SAS tokens | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-ED-002 | **[required]** Wire Service Bus triggers to Function App or Container App using managed identity connections<br /><br />NEVER: NEVER use connection strings for Service Bus triggers — use __fullyQualifiedNamespace with managed identity<br />NEVER: NEVER set lockDuration shorter than expected processing time — messages will be abandoned and redelivered<br />NEVER: NEVER disable deadLetteringOnMessageExpiration — expired messages will be silently lost<br />NEVER: NEVER share a single queue between multiple unrelated consumers — use topics with subscriptions instead | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-ED-003 | **[required]** Wire Event Hubs to Stream Analytics to Storage/SQL for real-time stream processing pipelines<br /><br />NEVER: NEVER use connection strings for Stream Analytics inputs or outputs — use authenticationMode: Msi<br />NEVER: NEVER use the $Default consumer group for Stream Analytics — create a dedicated consumer group<br />NEVER: NEVER set outputErrorPolicy to Drop in production — use Stop to surface data issues<br />NEVER: NEVER skip eventsOutOfOrderPolicy — unordered events corrupt aggregation results | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-ED-004 | **[required]** Configure dead-letter queues for Service Bus and dead-letter storage for Event Grid<br /><br />NEVER: NEVER disable deadLetteringOnMessageExpiration — expired messages are silently discarded<br />NEVER: NEVER set maxDeliveryCount below 3 — transient failures will prematurely dead-letter messages<br />NEVER: NEVER skip dead-letter configuration on Event Grid subscriptions — undeliverable events are lost permanently<br />NEVER: NEVER grant public access to dead-letter storage containers | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-ED-005 | **[required]** Implement poison message handling patterns for failed message processing<br /><br />NEVER: NEVER process events or messages without idempotency — at-least-once delivery means duplicates are expected<br />NEVER: NEVER ignore dead-letter queues — they contain messages that need investigation and potential replay<br />NEVER: NEVER set maxDeliveryCount to maximum (2147483647) — poison messages will retry indefinitely and block processing<br />NEVER: NEVER process poison messages in the same pipeline as normal messages — use a separate handler | `cloud-architect`, `app-developer`, `terraform-agent`, `bicep-agent` |

### Anti-Patterns

- **Don't**: Do not use connection strings for event source authentication
  **Instead**: Use managed identity with RBAC role assignments for all event source connections
- **Don't**: Do not skip dead-letter configuration on any event subscription or queue
  **Instead**: Always configure dead-letter storage for Event Grid and ensure deadLetteringOnMessageExpiration for Service Bus
- **Don't**: Do not process events without idempotency checks
  **Instead**: Use message deduplication (requiresDuplicateDetection) and implement idempotent event handlers

<details><summary>References</summary>

- [Event Grid dead-letter and retry](https://learn.microsoft.com/azure/event-grid/delivery-and-retry)
- [Service Bus dead-letter queues](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-dead-letter-queues)
- [Azure Functions Service Bus trigger](https://learn.microsoft.com/azure/azure-functions/functions-bindings-service-bus-trigger)
- [Stream Analytics with Event Hubs](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-define-inputs)
- [Event Grid managed identity delivery](https://learn.microsoft.com/azure/event-grid/managed-service-identity)

</details>

---

## Frontend Backend

**File**: `frontend-backend.policy.yaml`
**Services**: static-web-apps, app-service, container-apps, front-door

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| CC-INT-FB-001 | **[required]** Configure Static Web App with linked backend API for managed API routing and authentication passthrough<br /><br />NEVER: NEVER use SWA Free tier with linked backends — Standard SKU is required<br />NEVER: NEVER hardcode backend URLs in frontend JavaScript — use SWA linked backend for automatic /api/* routing<br />NEVER: NEVER expose API backend directly to the internet when SWA linked backend is configured — use SWA as the entry point<br />NEVER: NEVER store API keys or secrets in staticwebapp.config.json — use linked backend auth passthrough | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-FB-002 | **[required]** Configure CORS with explicit allowed origins on all API backends serving browser-based frontends<br /><br />NEVER: NEVER use wildcard (*) for allowedOrigins in production — enumerate specific frontend origins<br />NEVER: NEVER set supportCredentials/allowCredentials to true with wildcard origins — browsers reject this<br />NEVER: NEVER serve APIs without CORS restrictions when they are consumed by browser-based frontends<br />NEVER: NEVER expose Set-Cookie or Authorization in exposeHeaders<br />NEVER: NEVER omit maxAge/preflight-result-max-age — every request will trigger a preflight OPTIONS call | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-FB-003 | **[required]** Configure Azure Front Door or CDN with origin groups for frontend + API backend routing<br /><br />NEVER: NEVER expose backend APIs directly without Front Door or CDN in front — backends must not be the public entry point<br />NEVER: NEVER enable caching on API routes (/api/*) — API responses contain dynamic, user-specific data<br />NEVER: NEVER skip health probes on origin groups — unhealthy origins will receive traffic<br />NEVER: NEVER use HTTP for origin connections — set forwardingProtocol to HttpsOnly<br />NEVER: NEVER deploy Front Door without WAF security policy association | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| CC-INT-FB-004 | **[required]** Configure authentication using Easy Auth (App Service/Functions) or MSAL (SPA) with Entra ID<br /><br />NEVER: NEVER deploy frontend+backend applications without authentication — unauthenticated APIs allow unrestricted access<br />NEVER: NEVER hardcode client secrets in application code or config files — use Key Vault references<br />NEVER: NEVER use Easy Auth v1 (authsettings) — use v2 (authsettingsV2) which supports OpenID Connect<br />NEVER: NEVER set unauthenticatedClientAction to AllowAnonymous on API endpoints that require auth<br />NEVER: NEVER rely on client-side auth alone — always validate tokens server-side or via Easy Auth<br />NEVER: NEVER use default GitHub auth for enterprise SWA applications — configure custom Entra ID provider | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |

### Anti-Patterns

- **Don't**: Do not serve APIs without CORS restrictions from browser-based frontends
  **Instead**: Configure explicit allowed origins matching the frontend domain
- **Don't**: Do not expose backend services directly without CDN or gateway
  **Instead**: Use Front Door or SWA linked backend for frontend-to-API routing
- **Don't**: Do not use default GitHub auth for enterprise applications
  **Instead**: Configure custom Entra ID authentication via Easy Auth or MSAL

<details><summary>References</summary>

- [Static Web Apps linked backends](https://learn.microsoft.com/azure/static-web-apps/apis-container-apps)
- [Front Door origin groups](https://learn.microsoft.com/azure/frontdoor/origin)
- [App Service Easy Auth](https://learn.microsoft.com/azure/app-service/overview-authentication-authorization)
- [Static Web Apps custom authentication](https://learn.microsoft.com/azure/static-web-apps/authentication-custom)
- [Container Apps CORS policy](https://learn.microsoft.com/azure/container-apps/cors)

</details>

---

## Microservices

**File**: `microservices.policy.yaml`
**Services**: container-apps, app-service, application-insights

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| CC-INT-MS-001 | **[required]** Authenticate service-to-service calls via managed identity and RBAC — never shared keys or hardcoded tokens<br /><br />NEVER: NEVER hardcode service URLs in container images — pass them as environment variables or use service discovery<br />NEVER: NEVER use shared API keys or tokens for service-to-service auth — use managed identity with DefaultAzureCredential<br />NEVER: NEVER use the same managed identity across all services — use per-service identities for least privilege<br />NEVER: NEVER expose internal services externally (ingress.external: true) unless they serve external traffic | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-MS-002 | **[recommended]** Enable Dapr sidecar for service invocation, pub/sub, and state management in Container Apps<br /><br />NEVER: NEVER use connection strings in Dapr component metadata — use managed identity via azureClientId<br />NEVER: NEVER omit scopes on Dapr components — unscoped components are accessible to all apps in the environment<br />NEVER: NEVER set appPort incorrectly — Dapr cannot route to the application if the port is wrong<br />NEVER: NEVER use Dapr secrets component to store secrets — use Key Vault references in Container Apps secrets array | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-MS-003 | **[required]** Configure distributed tracing with Application Insights and OpenTelemetry for all microservices<br /><br />NEVER: NEVER deploy microservices without distributed tracing — cross-service debugging is impossible without it<br />NEVER: NEVER hardcode Application Insights connection strings in images — use Key Vault references or environment variables<br />NEVER: NEVER omit OTEL_SERVICE_NAME — traces without service names are unattributable<br />NEVER: NEVER enable public network access on Application Insights for production — use private endpoints | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer`, `monitoring-agent` |
| CC-INT-MS-004 | **[required]** Configure health checks (liveness and readiness probes) on all Container Apps and App Service instances<br /><br />NEVER: NEVER deploy microservices without liveness and readiness probes — unhealthy instances receive traffic and are not restarted<br />NEVER: NEVER use the same path for liveness and readiness probes — liveness checks if the process is alive, readiness checks if it can accept traffic<br />NEVER: NEVER set failureThreshold to 1 on liveness probes — a single failure will immediately restart the container<br />NEVER: NEVER skip startup probes on slow-starting containers — liveness probes will kill them before they are ready | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |
| CC-INT-MS-005 | **[recommended]** Configure circuit breaker and retry patterns using Dapr resiliency policies<br /><br />NEVER: NEVER make synchronous inter-service calls without timeouts — a hanging downstream service will exhaust caller resources<br />NEVER: NEVER retry non-idempotent operations (POST without idempotency key) — retries may duplicate side effects<br />NEVER: NEVER set circuit breaker threshold too low (< 3) — normal jitter will trip the breaker unnecessarily<br />NEVER: NEVER use linear retry for high-throughput services — use exponential backoff with jitter to prevent thundering herd | `cloud-architect`, `terraform-agent`, `bicep-agent`, `app-developer` |

### Anti-Patterns

- **Don't**: Do not hardcode service URLs in container images
  **Instead**: Use environment variables, Dapr service invocation, or internal DNS for service discovery
- **Don't**: Do not skip health probes on any microservice
  **Instead**: Configure startup, liveness, and readiness probes with appropriate thresholds
- **Don't**: Do not use synchronous calls without circuit breakers
  **Instead**: Configure Dapr resiliency policies or application-level circuit breakers with timeouts

<details><summary>References</summary>

- [Container Apps service-to-service communication](https://learn.microsoft.com/azure/container-apps/connect-apps)
- [Container Apps Dapr integration](https://learn.microsoft.com/azure/container-apps/dapr-overview)
- [Container Apps health probes](https://learn.microsoft.com/azure/container-apps/health-probes)
- [Application Insights with Container Apps](https://learn.microsoft.com/azure/container-apps/opentelemetry-agents)
- [Dapr resiliency policies](https://docs.dapr.io/operations/resiliency/policies/)

</details>

---
