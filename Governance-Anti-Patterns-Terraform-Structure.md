# Terraform Structure
Provider hygiene, version consistency, tag placement, and azapi conventions

**Domain:** `terraform_structure`

<hr />

### Checks (9)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#ANTI-TFS-001">ANTI-TFS-001</a></td><td>azurerm provider detected — use hashicorp/azapi provider with azapi_resource for all resources.</td></tr>
<tr><td><a href="#ANTI-TFS-002">ANTI-TFS-002</a></td><td>azurerm resource detected — use azapi_resource with the ARM resource type instead.</td></tr>
<tr><td><a href="#ANTI-TFS-003">ANTI-TFS-003</a></td><td>Random provider detected — use deterministic alternatives like substr(md5(...)).</td></tr>
<tr><td><a href="#ANTI-TFS-004">ANTI-TFS-004</a></td><td>Outdated azapi provider version detected — use ~> 2.x.</td></tr>
<tr><td><a href="#ANTI-TFS-005">ANTI-TFS-005</a></td><td>uuid() detected — use uuidv5() with a deterministic seed for reproducible GUIDs.</td></tr>
<tr><td><a href="#ANTI-TFS-006">ANTI-TFS-006</a></td><td>jsondecode() on azapi resource output — use .output.properties.* directly (azapi v2 syntax).</td></tr>
<tr><td><a href="#ANTI-TFS-007">ANTI-TFS-007</a></td><td>Accessing .output.properties.* without response_export_values — add response_export_values = ["*"] to the resource.</td></tr>
<tr><td><a href="#ANTI-TFS-008">ANTI-TFS-008</a></td><td>data.azurerm_client_config detected — use var.subscription_id and var.tenant_id instead.</td></tr>
<tr><td><a href="#ANTI-TFS-009">ANTI-TFS-009</a></td><td>data.azurerm_subscription detected — use var.subscription_id instead.</td></tr>
</tbody>
</table>

<hr />

## ANTI-TFS-001
azurerm provider detected — use hashicorp/azapi provider with azapi_resource for all resources.

**Rationale:** The azurerm provider is not used in this project. All resources use azapi_resource with ARM resource types.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'source  = "hashicorp/azurerm"'</li><li>'source = "hashicorp/azurerm"'</li><li>'provider "azurerm"'</li></ul></td><td><ul><li>'source = "hashicorp/azapi"'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-TFS-002
azurerm resource detected — use azapi_resource with the ARM resource type instead.

**Rationale:** azurerm_* resources require the azurerm provider which is not used; use azapi_resource with ARM resource types instead.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'azurerm_role_assignment'</li><li>'azurerm_monitor_metric_alert'</li><li>'azurerm_storage_management_policy'</li><li>'azurerm_key_vault_secret'</li><li>'azurerm_monitor_diagnostic_setting'</li></ul></td><td><ul><li>'Microsoft.Authorization/roleAssignments@'</li><li>'Microsoft.Insights/diagnosticSettings@'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-TFS-003
Random provider detected — use deterministic alternatives like substr(md5(...)).

**Rationale:** The random provider generates different values on each apply, breaking plan reproducibility and causing unnecessary resource recreation.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'source  = "hashicorp/random"'</li><li>'source = "hashicorp/random"'</li><li>'provider "random"'</li><li>'random_string'</li><li>'random_id'</li><li>'random_pet'</li></ul></td><td><ul><li>'substr(md5("deterministic-seed"), 0, 8)'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-TFS-004
Outdated azapi provider version detected — use ~> 2.x.

**Rationale:** azapi 1.x uses different output access patterns (jsondecode) and lacks v2 features like direct property access.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'~> 1.15'</li><li>'~> 1.14'</li><li>'~> 1.13'</li><li>'~> 1.12'</li><li>'~> 1.11'</li><li>'~> 1.10'</li></ul></td><td><ul><li>'~> 2.8'</li><li>'~> 2.'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-TFS-005
uuid() detected — use uuidv5() with a deterministic seed for reproducible GUIDs.

**Rationale:** uuid() generates a new value every time Terraform evaluates it, causing unnecessary resource recreation on every apply.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'uuid()'</li></ul></td><td><ul><li>'uuidv5("6ba7b811-9dad-11d1-80b4-00c04fd430c8", "deterministic-seed")'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-TFS-006
jsondecode() on azapi resource output — use .output.properties.* directly (azapi v2 syntax).

**Rationale:** azapi v2 provides direct property access via .output.properties.* — jsondecode is a v1 workaround that is unnecessary and error-prone.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'jsondecode(azapi_resource.'</li><li>'jsondecode( azapi_resource.'</li></ul></td><td><ul><li>'.output.properties.'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-TFS-007
Accessing .output.properties.* without response_export_values — add response_export_values = ["*"] to the resource.

**Rationale:** azapi_resource requires response_export_values to be set for any .output.properties.* access — without it, the value is null.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'.output.properties.'</li></ul></td><td><ul><li>'response_export_values = ["*"]'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-TFS-008
data.azurerm_client_config detected — use var.subscription_id and var.tenant_id instead.

**Rationale:** data.azurerm_client_config requires azurerm provider — use var.subscription_id and var.tenant_id instead.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'data.azurerm_client_config'</li><li>'data "azurerm_client_config"'</li></ul></td><td><ul><li>'var.subscription_id'</li><li>'var.tenant_id'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-TFS-009
data.azurerm_subscription detected — use var.subscription_id instead.

**Rationale:** data.azurerm_subscription requires azurerm provider — use var.subscription_id for subscription-level references.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'data.azurerm_subscription'</li><li>'data "azurerm_subscription"'</li></ul></td><td><ul><li>'var.subscription_id'</li></ul></td></tr>
</tbody>
</table>

<hr />
