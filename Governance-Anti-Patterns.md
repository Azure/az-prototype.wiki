# Anti-Patterns

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

**11 domains, 48 checks**

---

## Authentication

Authentication method and RBAC assignment detection

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-AUTH-001 | SQL authentication with username/password detected — use Microsoft Entra (Azure AD) authentication with managed identity.<br /><br />Triggers on: `sql authentication`, `username/password`, `sql_login`, `administrator_login_password`<br />Exempted by: `do not use sql authentication`, `avoid sql authentication`, `entra authentication` | _all agents_ |
| ANTI-AUTH-002 | Key Vault access policies detected — use enable_rbac_authorization = true with role assignments instead.<br /><br />Triggers on: `access_policy {`, `access_policy =`, `access policies`<br />Exempted by: `do not use access policies`, `avoid access policies`, `rbac_authorization` | _all agents_ |
| ANTI-AUTH-003 | Broad role assignment detected (Owner/Contributor at subscription/RG scope) -- use the most specific built-in role at the narrowest scope.<br /><br />Triggers on: `"owner"`, `"contributor"`<br />Exempted by: `built-in role`, `narrowest scope`, `least privilege`, `specific role`, `data owner` | _all agents_ |

---

## Bicep Structure

Bicep file structure, module conventions, and deployment script patterns

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-BCS-001 | Bicep resources defined inline in main.bicep instead of in modules. Use module references (module <name> './modules/<service>.bicep') for all resources.<br /><br />Triggers on: `resource `<br />Exempted by: `module `, `modules/`, `existing` | _all agents_ |
| ANTI-BCS-002 | listKeys() or listSas() detected — use managed identity with RBAC role assignments instead of extracting keys or SAS tokens.<br /><br />Triggers on: `listKeys(`, `listAccountSas(`, `listServiceSas(`<br />Exempted by: `Microsoft.ManagedIdentity/userAssignedIdentities`, `managedIdentity`, `identity` | _all agents_ |
| ANTI-BCS-003 | Hardcoded resource name detected — use variables with a consistent naming pattern (e.g., var resourceName = '${prefix}-${type}-${suffix}').<br /><br />Triggers on: `name: '`<br />Exempted by: `name: '${'`, `name: resourceName`, `name: storageAccountName`, `param `, `var ` | _all agents_ |
| ANTI-BCS-004 | Parameter missing @description decorator — all parameters must have @description decorators for documentation and discoverability.<br /><br />Triggers on: `param `<br />Exempted by: `@description(`, `@Description(` | _all agents_ |
| ANTI-BCS-005 | Modules referenced but no outputs declared — main.bicep must output all resource IDs, endpoints, and principal IDs from module outputs.<br /><br />Triggers on: `module `<br />Exempted by: `output ` | _all agents_ |
| ANTI-BCS-006 | deploy.sh missing error handling — script must start with set -euo pipefail for safe execution.<br /><br />Triggers on: `az deployment group create`<br />Exempted by: `set -euo pipefail`, `set -e` | _all agents_ |
| ANTI-BCS-007 | Outdated API version detected — use API versions from 2023 or later for current resource type definitions and feature support.<br /><br />Triggers on: `@2021-`, `@2020-`, `@2019-` | _all agents_ |

---

## Completeness

Structural gaps, incomplete scripts, and missing companion resources

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-COMP-001 | Local/key-based authentication is disabled but no managed identity or RBAC role assignment found in the same stage. Applications will be unable to authenticate.<br /><br />Triggers on: `local_authentication_disabled = true`, `local_auth_disabled = true`, `disableLocalAuth: true`, `shared_access_key_enabled = false`, `allowSharedKeyAccess: false`<br />Exempted by: `azurerm_user_assigned_identity`, `azurerm_role_assignment`, `azurerm_cosmosdb_sql_role_assignment`, `Microsoft.ManagedIdentity/userAssignedIdentities`, `roleAssignments` | _all agents_ |
| ANTI-COMP-002 | Incomplete color echo statement in deploy script — use uppercase color variables and close with ${NC}.<br /><br />Triggers on: `echo -e "${yellow}`, `echo -e "${red}`, `echo -e "${green}`<br />Exempted by: `${nc}` | _all agents_ |
| ANTI-COMP-003 | <br /><br />Triggers on: `terraform_remote_state` | _all agents_ |
| ANTI-COMP-004 | Data source references existing resource by hardcoded name — use terraform_remote_state or variables to reference resources from prior stages.<br /><br />Triggers on: `data "azurerm_resource_group"`, `data "azurerm_log_analytics_workspace"`, `data "azurerm_key_vault"`<br />Exempted by: `terraform_remote_state`, `data.terraform_remote_state`, `var.` | _all agents_ |
| ANTI-COMP-005 | Terraform config uses versions.tf — this WILL cause deployment failure. Provider configuration (terraform {}, required_providers, backend) must be in providers.tf only. Using both files causes duplicate required_providers blocks that break terraform init. Remove versions.tf and consolidate into providers.tf.<br /><br />Triggers on: `versions.tf`<br />Exempted by: `providers.tf` | _all agents_ |
| ANTI-COMP-006 | Backend config uses variable references — Terraform does not support variables in backend blocks. Use literal values or omit the backend to use local state.<br /><br />Triggers on: `var.tfstate_storage_account`, `var.backend_storage_account`, `var.state_storage_account` | _all agents_ |
| ANTI-COMP-007 | Backend config has empty required fields — terraform init will fail. Either provide literal values or omit the backend block to use local state.<br /><br />Triggers on: `storage_account_name = ""`, `container_name = ""`, `key = ""`, `resource_group_name = ""`<br />Exempted by: `backend "local"` | _all agents_ |
| ANTI-COMP-008 | Hardcoded upstream resource name detected — use terraform_remote_state outputs or variables to reference resources from other stages. NEVER hardcode resource names.<br /><br />Triggers on: `queueName = "zd-`, `queueName = "pi-`, `queueName = "pm-`, `queueName = "pc-`, `name = "zdacr`<br />Exempted by: `var.`, `local.`, `data.terraform_remote_state`, `data.azapi_resource` | _all agents_ |

---

## Containers

Container Apps, ACR, and container runtime configuration detection

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-CONT-001 | Secrets in environment variables detected — use Key Vault references with managed identity instead.<br /><br />Triggers on: `environment_variable`, `env_var`<br />Exempted by: `key vault`, `keyvault`, `managed identity`, `secret_ref`, `secretref` | _all agents_ |
| ANTI-CONT-002 | Container registry admin credentials detected — use managed identity with AcrPull role assignment.<br /><br />Triggers on: `admin_user_enabled = true`, `acrpush`<br />Exempted by: `managed identity`, `acrpull` | _all agents_ |

---

## Cost

Oversized SKUs, missing autoscale, and cost-inefficient configurations

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-COST-001 | Premium SKU detected — consider Standard or Basic tier for POC workloads to reduce cost.<br /><br />Triggers on: `sku_name = "p1v3"`, `sku_name = "p2v3"`, `sku_name = "p3v3"`, `sku_name = "premium"`<br />Exempted by: `production`, `high availability`, `performance requirement` | _all agents_ |
| ANTI-COST-002 | Minimum instances set to 1 — consider 0 for dev/test to avoid idle costs.<br /><br />Triggers on: `min_replicas = 1`, `minimum_instance_count = 1`<br />Exempted by: `production`, `always-on`, `high availability` | _all agents_ |
| ANTI-COST-003 | Reserved capacity in POC — reserved instances lock in commitment; use pay-as-you-go for prototypes.<br /><br />Triggers on: `reserved_capacity`, `reserved_instance`<br />Exempted by: `production`, `cost analysis` | _all agents_ |

---

## Encryption

TLS enforcement, encryption at rest, and transport security detection

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-ENC-001 | Outdated TLS version detected — enforce minimum TLS 1.2 for all connections.<br /><br />Triggers on: `min_tls_version = "1.0"`, `min_tls_version = "1.1"`, `minimum_tls_version = "1.0"`, `minimum_tls_version = "1.1"`, `tls1_0` | _all agents_ |
| ANTI-ENC-002 | HTTPS enforcement disabled — set https_only = true to redirect all HTTP to HTTPS.<br /><br />Triggers on: `https_only = false`, `https_required = false` | _all agents_ |
| ANTI-ENC-003 | SSL enforcement disabled — enable SSL enforcement with TLS 1.2 minimum.<br /><br />Triggers on: `ssl_enforcement_enabled = false`, `ssl_minimal_tls_version_enforced = "tldisabled"` | _all agents_ |

---

## Monitoring

Logging, diagnostics, and observability gap detection

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-MON-001 | Log retention set to 0 days — configure at least 30 days for compliance and incident investigation.<br /><br />Triggers on: `retention_in_days = 0`, `retention_days = 0` | _all agents_ |
| ANTI-MON-002 | Diagnostic logs or metrics disabled — enable logging for all PaaS resources.<br /><br />Triggers on: `enabled_log_category = []`, `logs_enabled = false`, `metrics_enabled = false` | _all agents_ |

---

## Networking

Network isolation, firewall rules, and public exposure detection

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-NET-001 | Public network access is enabled — disable public access and use private endpoints or service endpoints. This applies to ALL environments including POC.<br /><br />Triggers on: `public_network_access_enabled = true`, `public_network_access = "enabled"`, `publicnetworkaccess = "enabled"`, `publicnetworkaccessforingestion = "enabled"`, `publicnetworkaccessforquery = "enabled"`<br />Exempted by: `public_network_access_enabled = false`, `publicnetworkaccess = "disabled"`, `publicnetworkaccessforingestion = "disabled"`, `publicnetworkaccessforquery = "disabled"`, `public_network_access_enabled = var.` | _all agents_ |
| ANTI-NET-002 | Overly permissive network rule detected (0.0.0.0/0) — use specific IP ranges or service tags.<br /><br />Triggers on: `0.0.0.0/0`, `0.0.0.0-255.255.255.255`<br />Exempted by: `do not allow 0.0.0.0`, `avoid 0.0.0.0` | _all agents_ |
| ANTI-NET-003 | Direct external ingress detected — consider using API Management or Front Door as a gateway.<br /><br />Triggers on: `ingress_type = "external"`, `external_enabled = true`<br />Exempted by: `apim`, `api management`, `front door`, `application gateway` | _all agents_ |
| ANTI-NET-004 | VNET integration disabled — enable VNET integration for backend connectivity to private resources.<br /><br />Triggers on: `vnet_route_all_enabled = false`, `virtual_network_subnet_id = null` | _all agents_ |
| ANTI-NET-005 | Empty IP restrictions — configure IP restrictions or use VNET integration to limit access.<br /><br />Triggers on: `ip_restriction = []`, `scm_ip_restriction = []`<br />Exempted by: `allow all`, `development` | _all agents_ |

---

## Security

Credentials, secrets, and insecure configuration detection

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-SEC-001 | Possible credential/secret in output — use managed identity instead of connection strings or keys.<br /><br />Triggers on: `connection_string`, `connectionstring`, `access_key`, `accesskey`, `account_key`<br />Exempted by: `applicationinsights_connection_string`, `appinsights_connection_string`, `application_insights_connection_string`, `appinsights_connectionstring`, `.properties.connectionstring` | _all agents_ |
| ANTI-SEC-002 | Admin credentials detected — use managed identity or RBAC-based authentication instead.<br /><br />Triggers on: `admin_enabled = true`, `admin_username`, `admin_password` | _all agents_ |
| ANTI-SEC-003 | Possible hard-coded value detected — externalize secrets to Key Vault or use managed identity.<br /><br />Triggers on: `hardcoded`, `hard-coded`, `hard coded`<br />Exempted by: `do not hardcode`, `avoid hardcod`, `never hardcode`, `don't hardcode`, `possible hard-coded value detected` | _all agents_ |
| ANTI-SEC-004 | Encryption at rest appears disabled — leave default encryption enabled on all data services.<br /><br />Triggers on: `disable_tde`, `transparent_data_encryption = false`, `encryption_at_rest = false` | _all agents_ |
| ANTI-SEC-005 | Sensitive value exposed as Terraform output — remove this output entirely. Use managed identity instead of keys.<br /><br />Triggers on: `output "cosmos_account_primary_key"`, `output "cosmos_primary_key"`, `output "cosmos_connection_strings"`, `output "primary_key"`, `output "primary_connection_string"`<br />Exempted by: `deprecated`, `do not use` | _all agents_ |
| ANTI-SEC-006 | Output marked as 'do not use' should be removed entirely, not left with a warning. Omit sensitive outputs.<br /><br />Triggers on: `DO NOT USE - use managed identity`, `DEPRECATED: Use managed identity`, `WARNING: Do not use` | _all agents_ |

---

## Storage

Storage account, Cosmos DB, and data service configuration detection

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-STOR-001 | Account-level key access detected — use Microsoft Entra RBAC with managed identity instead.<br /><br />Triggers on: `account-level keys`, `account_key_enabled`, `shared_key_access = true`<br />Exempted by: `do not use account-level keys`, `disable shared key` | _all agents_ |
| ANTI-STOR-002 | Public blob access enabled — disable public access and use SAS tokens or managed identity.<br /><br />Triggers on: `allow_blob_public_access = true`, `public_access = "blob"`, `public_access = "container"` | _all agents_ |

---

## Terraform Structure

Provider hygiene, version consistency, tag placement, and azapi conventions

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-TFS-001 | azurerm provider declared — use hashicorp/azapi for all Azure resources. The only allowed provider is hashicorp/azapi.<br /><br />Triggers on: `source  = "hashicorp/azurerm"`, `source = "hashicorp/azurerm"`, `provider "azurerm"`<br />Exempted by: `# do not use azurerm`, `# never use azurerm`, `never declare the azurerm` | _all agents_ |
| ANTI-TFS-002 | azurerm resource detected — use azapi_resource with the corresponding ARM resource type instead (e.g., Microsoft.Authorization/roleAssignments@2022-04-01).<br /><br />Triggers on: `azurerm_role_assignment`, `azurerm_monitor_metric_alert`, `azurerm_storage_management_policy`, `azurerm_key_vault_secret`, `azurerm_monitor_diagnostic_setting`<br />Exempted by: `# do not use azurerm`, `never use azurerm` | _all agents_ |
| ANTI-TFS-003 | random provider detected — use Terraform built-in functions (e.g., substr(md5("seed"), 0, 8)) instead of the random provider.<br /><br />Triggers on: `source  = "hashicorp/random"`, `source = "hashicorp/random"`, `provider "random"`, `random_string`, `random_id`<br />Exempted by: `# do not use random` | _all agents_ |
| ANTI-TFS-004 | azapi v1.x version detected — use ~> 2.8.0 or later. v1.x has different tag placement and output access semantics that are incompatible with v2.x patterns.<br /><br />Triggers on: `~> 1.15`, `~> 1.14`, `~> 1.13`, `~> 1.12`, `~> 1.11` | _all agents_ |
| ANTI-TFS-005 | Non-deterministic uuid() detected — use uuidv5() with deterministic seeds (resource ID + principal ID + role ID) to ensure idempotent plans.<br /><br />Triggers on: `uuid()`<br />Exempted by: `uuidv5`, `# never use uuid`, `do not use uuid` | _all agents_ |
| ANTI-TFS-006 | jsondecode() on azapi_resource output detected — in azapi v2.x, output is already a parsed object. Access directly via .output.properties.PropertyName.<br /><br />Triggers on: `jsondecode(azapi_resource.`, `jsondecode( azapi_resource.`<br />Exempted by: `# jsondecode is for v1.x` | _all agents_ |
| ANTI-TFS-007 | .output.properties referenced but no response_export_values declaration found in this file. Add response_export_values = ["*"] to the azapi_resource whose output properties are being referenced.<br /><br />Triggers on: `.output.properties.`<br />Exempted by: `response_export_values` | _all agents_ |

---
