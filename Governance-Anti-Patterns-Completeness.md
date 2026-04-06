# Completeness
Structural gaps, incomplete scripts, and missing companion resources

**Domain:** `completeness`

<hr />

### Checks (11)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#ANTI-COMP-001">ANTI-COMP-001</a></td><td>Local auth disabled but no managed identity or role assignment detected — include both when disabling local auth.</td></tr>
<tr><td><a href="#ANTI-COMP-002">ANTI-COMP-002</a></td><td>Deploy script uses lowercase color variables — use UPPERCASE (YELLOW, RED, GREEN, NC).</td></tr>
<tr><td><a href="#ANTI-COMP-003">ANTI-COMP-003</a></td><td>azurerm data source detected — use terraform_remote_state or input variables to reference prior-stage resources.</td></tr>
<tr><td><a href="#ANTI-COMP-004">ANTI-COMP-004</a></td><td>versions.tf detected — consolidate terraform {}, required_providers, and backend into providers.tf only.</td></tr>
<tr><td><a href="#ANTI-COMP-005">ANTI-COMP-005</a></td><td>Variable reference in backend block — backend blocks only support literal values, not variables.</td></tr>
<tr><td><a href="#ANTI-COMP-006">ANTI-COMP-006</a></td><td>Empty backend configuration values detected — provide literal values or use local backend.</td></tr>
<tr><td><a href="#ANTI-COMP-007">ANTI-COMP-007</a></td><td>Hardcoded resource name with naming convention prefix detected — use variables or remote state outputs.</td></tr>
<tr><td><a href="#ANTI-COMP-008">ANTI-COMP-008</a></td><td>Storage Blob Delegator role detected — use Storage Blob Data Contributor (ba92f5b4) for blob data access.</td></tr>
<tr><td><a href="#ANTI-COMP-009">ANTI-COMP-009</a></td><td>capacityMode does not exist in Cosmos DB ARM schema — use capabilities = [{ name = "EnableServerless" }] instead.</td></tr>
<tr><td><a href="#ANTI-COMP-010">ANTI-COMP-010</a></td><td>Use an azapi_resource for blobServices/default and reference its .id for diagnostic settings parent_id.</td></tr>
<tr><td><a href="#ANTI-COMP-011">ANTI-COMP-011</a></td><td>azapi_resource may be missing parent_id — every azapi_resource MUST have parent_id set.</td></tr>
</tbody>
</table>

<hr />

## ANTI-COMP-001
Local auth disabled but no managed identity or role assignment detected — include both when disabling local auth.

**Rationale:** Disabling local auth without providing an alternative identity causes authentication failures at runtime.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Storage/storageAccounts</li><li>Microsoft.ServiceBus/namespaces</li><li>Microsoft.EventHub/namespaces</li><li>Microsoft.CognitiveServices/accounts</li><li>Microsoft.ContainerRegistry/registries</li><li>Microsoft.OperationalInsights/workspaces</li></ul></td><td><ul><li>'local_authentication_disabled = true'</li><li>'local_auth_disabled = true'</li><li>'disableLocalAuth: true'</li><li>'shared_access_key_enabled = false'</li><li>'allowSharedKeyAccess: false'</li></ul></td><td><ul><li>'Microsoft.ManagedIdentity/userAssignedIdentities'</li><li>'Microsoft.Authorization/roleAssignments'</li><li>'# Include managed identity AND role assignment when disabling local auth'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COMP-002
Deploy script uses lowercase color variables — use UPPERCASE (YELLOW, RED, GREEN, NC).

**Rationale:** Bash convention uses UPPERCASE for constants; lowercase color variables conflict with common variable names.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'echo -e "${yellow}'</li><li>'echo -e "${red}'</li><li>'echo -e "${green}'</li></ul></td><td><ul><li>'echo -e "${YELLOW}message${NC}"'</li><li>'echo -e "${RED}message${NC}"'</li><li>'echo -e "${GREEN}message${NC}"'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COMP-003
azurerm data source detected — use terraform_remote_state or input variables to reference prior-stage resources.

**Rationale:** azurerm data sources require the azurerm provider which is not used in this project — use remote state or variables instead.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'data "azurerm_resource_group"'</li><li>'data "azurerm_log_analytics_workspace"'</li><li>'data "azurerm_key_vault"'</li><li>'data "azurerm_storage_account"'</li><li>'data "azurerm_container_registry"'</li></ul></td><td><ul><li>'data.terraform_remote_state.stage_name.outputs.resource_id'</li><li>'var.resource_group_name'</li><li>'# Reference prior-stage resources via remote state or input variables'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COMP-004
versions.tf detected — consolidate terraform {}, required_providers, and backend into providers.tf only.

**Rationale:** This project consolidates terraform {}, required_providers, and backend into providers.tf — a separate versions.tf causes confusion.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'versions.tf'</li></ul></td><td><ul><li>'providers.tf'</li><li>'# Consolidate terraform {}, required_providers, and backend into providers.tf only'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COMP-005
Variable reference in backend block — backend blocks only support literal values, not variables.

**Rationale:** Terraform backend configuration blocks cannot use variables, locals, or data sources — only literal values are supported.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'var.tfstate_storage_account'</li><li>'var.backend_storage_account'</li><li>'var.state_storage_account'</li></ul></td><td><ul><li>'storage_account_name = "mystorageaccount"'</li><li>'# Use literal values in backend blocks — variables are not supported'</li><li>'backend "local" {}'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COMP-006
Empty backend configuration values detected — provide literal values or use local backend.

**Rationale:** Empty backend configuration values cause Terraform init failures or silent fallback to defaults.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'storage_account_name = ""'</li><li>'container_name = ""'</li><li>'key = ""'</li><li>'resource_group_name = ""'</li></ul></td><td><ul><li>'storage_account_name = "tfstate12345"'</li><li>'container_name = "tfstate"'</li><li>'key = "stage-name.tfstate"'</li><li>'backend "local" {}'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COMP-007
Hardcoded resource name with naming convention prefix detected — use variables or remote state outputs.

**Rationale:** Hardcoded names with zone prefixes (zd-, pm-, pc-) break when naming conventions change or resources are reused across environments.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'queueName = "zd-'</li><li>'queueName = "pi-'</li><li>'queueName = "pm-'</li><li>'queueName = "pc-'</li><li>'name = "zdacr'</li><li>'name = "zdst'</li><li>'resource_group_name = "zd-rg-'</li><li>'resource_group_name = "pi-rg-'</li><li>'resource_group_name = "pm-rg-'</li></ul></td><td><ul><li>'data.terraform_remote_state.stage.outputs.queue_name'</li><li>'var.resource_group_name'</li><li>'local.resource_group_name'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COMP-008
Storage Blob Delegator role detected — use Storage Blob Data Contributor (ba92f5b4) for blob data access.

**Rationale:** Storage Blob Delegator only grants User Delegation Key access — applications need Storage Blob Data Contributor for actual blob read/write.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Storage/storageAccounts</li></ul></td><td><ul><li>'storage blob delegator'</li></ul></td><td><ul><li>'Storage Blob Data Contributor'</li><li>'# ba92f5b4-2d11-453d-a403-e96b0029c9fe'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COMP-009
capacityMode does not exist in Cosmos DB ARM schema — use capabilities = [{ name = "EnableServerless" }] instead.

**Rationale:** The Cosmos DB ARM schema does not have a capacityMode property. Setting it is silently ignored and serverless mode is not activated.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.DocumentDB/databaseAccounts</li></ul></td><td><ul><li>'capacitymode = "serverless"'</li><li>'capacitymode'</li></ul></td><td><ul><li>'capabilities = [{ name = "EnableServerless" }]'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COMP-010
Use an azapi_resource for blobServices/default and reference its .id for diagnostic settings parent_id.

**Rationale:** String interpolation for ARM child resource IDs is fragile and breaks when the resource ID format changes.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Storage/storageAccounts</li></ul></td><td><ul><li>'/blobservices/default'</li></ul></td><td><ul><li>'parent_id = azapi_resource.blob_service.id'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COMP-011
azapi_resource may be missing parent_id — every azapi_resource MUST have parent_id set.

**Rationale:** The azapi provider requires parent_id on all resources. Omitting it causes terraform plan failure. For resource groups, parent_id is /subscriptions/${var.subscription_id}. For child resources, parent_id is the parent resource ID.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Resources/resourceGroups</li></ul></td><td><ul><li>'!parent_id'</li></ul></td><td><ul><li>'parent_id = "/subscriptions/${var.subscription_id}"'</li></ul></td></tr>
</tbody>
</table>

<hr />
