# Completeness

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Structural gaps, incomplete scripts, and missing companion resources

**9 checks**

---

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
| ANTI-COMP-009 | Storage Blob Delegator role detected. This role only grants User Delegation Key access, NOT actual blob read/write. Use Storage Blob Data Contributor (ba92f5b4-2d11-453d-a403-e96b0029c9fe) for blob data access.<br /><br />Triggers on: `storage blob delegator`<br />Exempted by: `storage blob data contributor`, `storage blob data reader` | _all agents_ |

### ANTI-COMP-001

Local/key-based authentication is disabled but no managed identity or RBAC role assignment found in the same stage. Applications will be unable to authenticate.

**Triggers on**:

- `local_authentication_disabled = true`
- `local_auth_disabled = true`
- `disableLocalAuth: true`
- `shared_access_key_enabled = false`
- `allowSharedKeyAccess: false`

**Exempted by**:

- `azurerm_user_assigned_identity`
- `azurerm_role_assignment`
- `azurerm_cosmosdb_sql_role_assignment`
- `Microsoft.ManagedIdentity/userAssignedIdentities`
- `roleAssignments`
- `user_assigned_identity`

**Correct patterns**:

- `azurerm_user_assigned_identity`
- `azurerm_role_assignment`
- `Microsoft.ManagedIdentity/userAssignedIdentities`
- `# Include managed identity AND role assignment when disabling local auth`

---

### ANTI-COMP-002

Incomplete color echo statement in deploy script — use uppercase color variables and close with ${NC}.

**Triggers on**:

- `echo -e "${yellow}`
- `echo -e "${red}`
- `echo -e "${green}`

**Exempted by**:

- `${nc}`

**Correct patterns**:

- `echo -e "${YELLOW}message${NC}"`
- `echo -e "${RED}message${NC}"`
- `echo -e "${GREEN}message${NC}"`

---

### ANTI-COMP-004

Data source references existing resource by hardcoded name — use terraform_remote_state or variables to reference resources from prior stages.

**Triggers on**:

- `data "azurerm_resource_group"`
- `data "azurerm_log_analytics_workspace"`
- `data "azurerm_key_vault"`

**Exempted by**:

- `terraform_remote_state`
- `data.terraform_remote_state`
- `var.`

**Correct patterns**:

- `data.terraform_remote_state.stage_name.outputs.resource_id`
- `var.resource_group_name`
- `# Reference prior-stage resources via remote state or input variables`

---

### ANTI-COMP-005

Terraform config uses versions.tf — this WILL cause deployment failure. Provider configuration (terraform {}, required_providers, backend) must be in providers.tf only. Using both files causes duplicate required_providers blocks that break terraform init. Remove versions.tf and consolidate into providers.tf.

**Triggers on**:

- `versions.tf`

**Exempted by**:

- `providers.tf`

**Correct patterns**:

- `providers.tf`
- `# Consolidate terraform {}, required_providers, and backend into providers.tf only`

---

### ANTI-COMP-006

Backend config uses variable references — Terraform does not support variables in backend blocks. Use literal values or omit the backend to use local state.

**Triggers on**:

- `var.tfstate_storage_account`
- `var.backend_storage_account`
- `var.state_storage_account`

**Correct patterns**:

- `storage_account_name = "mystorageaccount"`
- `# Use literal values in backend blocks — variables are not supported`
- `backend "local" {}`

---

### ANTI-COMP-007

Backend config has empty required fields — terraform init will fail. Either provide literal values or omit the backend block to use local state.

**Triggers on**:

- `storage_account_name = ""`
- `container_name = ""`
- `key = ""`
- `resource_group_name = ""`

**Exempted by**:

- `backend "local"`

**Correct patterns**:

- `storage_account_name = "tfstate12345"`
- `container_name = "tfstate"`
- `key = "stage-name.tfstate"`
- `backend "local" {}`
- `# Provide literal values or use local backend`

---

### ANTI-COMP-008

Hardcoded upstream resource name detected — use terraform_remote_state outputs or variables to reference resources from other stages. NEVER hardcode resource names.

**Triggers on**:

- `queueName = "zd-`
- `queueName = "pi-`
- `queueName = "pm-`
- `queueName = "pc-`
- `name = "zdacr`
- `name = "zdst`
- `resource_group_name = "zd-rg-`
- `resource_group_name = "pi-rg-`
- `resource_group_name = "pm-rg-`

**Exempted by**:

- `var.`
- `local.`
- `data.terraform_remote_state`
- `data.azapi_resource`

**Correct patterns**:

- `data.terraform_remote_state.stage.outputs.queue_name`
- `var.resource_group_name`
- `local.resource_group_name`

---

### ANTI-COMP-009

Storage Blob Delegator role detected. This role only grants User Delegation Key access, NOT actual blob read/write. Use Storage Blob Data Contributor (ba92f5b4-2d11-453d-a403-e96b0029c9fe) for blob data access.

**Triggers on**:

- `storage blob delegator`

**Exempted by**:

- `storage blob data contributor`
- `storage blob data reader`

**Correct patterns**:

- `Storage Blob Data Contributor`
- `# ba92f5b4-2d11-453d-a403-e96b0029c9fe`

---
