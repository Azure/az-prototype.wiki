# Anti-Patterns

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

**10 domains, 41 checks**

---

## Authentication

Authentication method and RBAC assignment detection

**3 checks**

1. **SQL authentication with username/password detected — use Microsoft Entra (Azure AD) authentication with managed identity.**
   - Triggers on: `sql authentication`, `username/password`, `sql_login`
   - Exempted by: `do not use sql authentication`, `avoid sql authentication`, `entra authentication`
2. **Key Vault access policies detected — use enable_rbac_authorization = true with role assignments instead.**
   - Triggers on: `access_policy {`, `access_policy =`, `access policies`
   - Exempted by: `do not use access policies`, `avoid access policies`, `rbac_authorization`
3. **Broad role assignment detected (Owner/Contributor at subscription/RG scope) -- use the most specific built-in role at the narrowest scope.**
   - Triggers on: `"owner"`, `"contributor"`
   - Exempted by: `built-in role`, `narrowest scope`, `least privilege`

---

## Completeness

Structural gaps, incomplete scripts, and missing companion resources

**8 checks**

1. **Local/key-based authentication is disabled but no managed identity or RBAC role assignment found in the same stage. Applications will be unable to authenticate.**
   - Triggers on: `local_authentication_disabled = true`, `local_auth_disabled = true`, `disableLocalAuth: true`
   - Exempted by: `azurerm_user_assigned_identity`, `azurerm_role_assignment`, `azurerm_cosmosdb_sql_role_assignment`
2. **Incomplete color echo statement in deploy script — use uppercase color variables and close with ${NC}.**
   - Triggers on: `echo -e "${yellow}`, `echo -e "${red}`, `echo -e "${green}`
   - Exempted by: `${nc}`
4. **Data source references existing resource by hardcoded name — use terraform_remote_state or variables to reference resources from prior stages.**
   - Triggers on: `data "azurerm_resource_group"`, `data "azurerm_log_analytics_workspace"`, `data "azurerm_key_vault"`
   - Exempted by: `terraform_remote_state`, `data.terraform_remote_state`, `var.`
5. **Terraform config uses versions.tf — this WILL cause deployment failure. Provider configuration (terraform {}, required_providers, backend) must be in providers.tf only. Using both files causes duplicate required_providers blocks that break terraform init. Remove versions.tf and consolidate into providers.tf.**
   - Triggers on: `versions.tf`
   - Exempted by: `providers.tf`
6. **Backend config uses variable references — Terraform does not support variables in backend blocks. Use literal values or omit the backend to use local state.**
   - Triggers on: `var.tfstate_storage_account`, `var.backend_storage_account`, `var.state_storage_account`
7. **Backend config has empty required fields — terraform init will fail. Either provide literal values or omit the backend block to use local state.**
   - Triggers on: `storage_account_name = ""`, `container_name = ""`, `key = ""`
   - Exempted by: `backend "local"`
8. **Hardcoded upstream resource name detected — use terraform_remote_state outputs or variables to reference resources from other stages. NEVER hardcode resource names.**
   - Triggers on: `queueName = "zd-`, `queueName = "pi-`, `queueName = "pm-`
   - Exempted by: `var.`, `local.`, `data.terraform_remote_state`

---

## Containers

Container Apps, ACR, and container runtime configuration detection

**2 checks**

1. **Secrets in environment variables detected — use Key Vault references with managed identity instead.**
   - Triggers on: `environment_variable`, `env_var`
   - Exempted by: `key vault`, `keyvault`, `managed identity`
2. **Container registry admin credentials detected — use managed identity with AcrPull role assignment.**
   - Triggers on: `admin_user_enabled = true`, `acrpush`
   - Exempted by: `managed identity`, `acrpull`

---

## Cost

Oversized SKUs, missing autoscale, and cost-inefficient configurations

**3 checks**

1. **Premium SKU detected — consider Standard or Basic tier for POC workloads to reduce cost.**
   - Triggers on: `sku_name = "p1v3"`, `sku_name = "p2v3"`, `sku_name = "p3v3"`
   - Exempted by: `production`, `high availability`, `performance requirement`
2. **Minimum instances set to 1 — consider 0 for dev/test to avoid idle costs.**
   - Triggers on: `min_replicas = 1`, `minimum_instance_count = 1`
   - Exempted by: `production`, `always-on`, `high availability`
3. **Reserved capacity in POC — reserved instances lock in commitment; use pay-as-you-go for prototypes.**
   - Triggers on: `reserved_capacity`, `reserved_instance`
   - Exempted by: `production`, `cost analysis`

---

## Encryption

TLS enforcement, encryption at rest, and transport security detection

**3 checks**

1. **Outdated TLS version detected — enforce minimum TLS 1.2 for all connections.**
   - Triggers on: `min_tls_version = "1.0"`, `min_tls_version = "1.1"`, `minimum_tls_version = "1.0"`
2. **HTTPS enforcement disabled — set https_only = true to redirect all HTTP to HTTPS.**
   - Triggers on: `https_only = false`, `https_required = false`
3. **SSL enforcement disabled — enable SSL enforcement with TLS 1.2 minimum.**
   - Triggers on: `ssl_enforcement_enabled = false`, `ssl_minimal_tls_version_enforced = "tldisabled"`

---

## Monitoring

Logging, diagnostics, and observability gap detection

**2 checks**

1. **Log retention set to 0 days — configure at least 30 days for compliance and incident investigation.**
   - Triggers on: `retention_in_days = 0`, `retention_days = 0`
2. **Diagnostic logs or metrics disabled — enable logging for all PaaS resources.**
   - Triggers on: `enabled_log_category = []`, `logs_enabled = false`, `metrics_enabled = false`

---

## Networking

Network isolation, firewall rules, and public exposure detection

**5 checks**

1. **Public network access is enabled — disable public access and use private endpoints or service endpoints. This applies to ALL environments including POC.**
   - Triggers on: `public_network_access_enabled = true`, `public_network_access = "enabled"`, `publicnetworkaccess = "enabled"`
   - Exempted by: `public_network_access_enabled = false`, `publicnetworkaccess = "disabled"`, `publicnetworkaccessforingestion = "disabled"`
2. **Overly permissive network rule detected (0.0.0.0/0) — use specific IP ranges or service tags.**
   - Triggers on: `0.0.0.0/0`, `0.0.0.0-255.255.255.255`
   - Exempted by: `do not allow 0.0.0.0`, `avoid 0.0.0.0`
3. **Direct external ingress detected — consider using API Management or Front Door as a gateway.**
   - Triggers on: `ingress_type = "external"`, `external_enabled = true`
   - Exempted by: `apim`, `api management`, `front door`
4. **VNET integration disabled — enable VNET integration for backend connectivity to private resources.**
   - Triggers on: `vnet_route_all_enabled = false`, `virtual_network_subnet_id = null`
5. **Empty IP restrictions — configure IP restrictions or use VNET integration to limit access.**
   - Triggers on: `ip_restriction = []`, `scm_ip_restriction = []`
   - Exempted by: `allow all`, `development`

---

## Security

Credentials, secrets, and insecure configuration detection

**6 checks**

1. **Possible credential/secret in output — use managed identity instead of connection strings or keys.**
   - Triggers on: `connection_string`, `connectionstring`, `access_key`
   - Exempted by: `applicationinsights_connection_string`, `appinsights_connection_string`, `application_insights_connection_string`
2. **Admin credentials detected — use managed identity or RBAC-based authentication instead.**
   - Triggers on: `admin_enabled = true`, `admin_username`, `admin_password`
3. **Possible hard-coded value detected — externalize secrets to Key Vault or use managed identity.**
   - Triggers on: `hardcoded`, `hard-coded`, `hard coded`
   - Exempted by: `do not hardcode`, `avoid hardcod`, `never hardcode`
4. **Encryption at rest appears disabled — leave default encryption enabled on all data services.**
   - Triggers on: `disable_tde`, `transparent_data_encryption = false`, `encryption_at_rest = false`
5. **Sensitive value exposed as Terraform output — remove this output entirely. Use managed identity instead of keys.**
   - Triggers on: `output "cosmos_account_primary_key"`, `output "cosmos_primary_key"`, `output "cosmos_connection_strings"`
   - Exempted by: `deprecated`, `do not use`
6. **Output marked as 'do not use' should be removed entirely, not left with a warning. Omit sensitive outputs.**
   - Triggers on: `DO NOT USE - use managed identity`, `DEPRECATED: Use managed identity`, `WARNING: Do not use`

---

## Storage

Storage account, Cosmos DB, and data service configuration detection

**2 checks**

1. **Account-level key access detected — use Microsoft Entra RBAC with managed identity instead.**
   - Triggers on: `account-level keys`, `account_key_enabled`, `shared_key_access = true`
   - Exempted by: `do not use account-level keys`, `disable shared key`
2. **Public blob access enabled — disable public access and use SAS tokens or managed identity.**
   - Triggers on: `allow_blob_public_access = true`, `public_access = "blob"`, `public_access = "container"`

---

## Terraform Structure

Provider hygiene, version consistency, tag placement, and azapi conventions

**7 checks**

1. **azurerm provider declared — use hashicorp/azapi for all Azure resources. The only allowed provider is hashicorp/azapi.**
   - Triggers on: `source  = "hashicorp/azurerm"`, `source = "hashicorp/azurerm"`, `provider "azurerm"`
   - Exempted by: `# do not use azurerm`, `# never use azurerm`, `never declare the azurerm`
2. **azurerm resource detected — use azapi_resource with the corresponding ARM resource type instead (e.g., Microsoft.Authorization/roleAssignments@2022-04-01).**
   - Triggers on: `azurerm_role_assignment`, `azurerm_monitor_metric_alert`, `azurerm_storage_management_policy`
   - Exempted by: `# do not use azurerm`, `never use azurerm`
3. **random provider detected — use Terraform built-in functions (e.g., substr(md5("seed"), 0, 8)) instead of the random provider.**
   - Triggers on: `source  = "hashicorp/random"`, `source = "hashicorp/random"`, `provider "random"`
   - Exempted by: `# do not use random`
4. **azapi v1.x version detected — use ~> 2.8.0 or later. v1.x has different tag placement and output access semantics that are incompatible with v2.x patterns.**
   - Triggers on: `~> 1.15`, `~> 1.14`, `~> 1.13`
5. **Non-deterministic uuid() detected — use uuidv5() with deterministic seeds (resource ID + principal ID + role ID) to ensure idempotent plans.**
   - Triggers on: `uuid()`
   - Exempted by: `uuidv5`, `# never use uuid`, `do not use uuid`
6. **jsondecode() on azapi_resource output detected — in azapi v2.x, output is already a parsed object. Access directly via .output.properties.PropertyName.**
   - Triggers on: `jsondecode(azapi_resource.`, `jsondecode( azapi_resource.`
   - Exempted by: `# jsondecode is for v1.x`
7. **.output.properties referenced but no response_export_values declaration found in this file. Add response_export_values = ["*"] to the azapi_resource whose output properties are being referenced.**
   - Triggers on: `.output.properties.`
   - Exempted by: `response_export_values`

---
