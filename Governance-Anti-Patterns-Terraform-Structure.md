# Terraform Structure

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Provider hygiene, version consistency, tag placement, and azapi conventions

**Applies to**: `terraform`

**7 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-TFS-001 | azurerm provider declared — use hashicorp/azapi for all Azure resources. The only allowed provider is hashicorp/azapi.<br /><br />Triggers on: `source  = "hashicorp/azurerm"`, `source = "hashicorp/azurerm"`, `provider "azurerm"`<br />Exempted by: `# do not use azurerm`, `# never use azurerm`, `never declare the azurerm` | _all agents_ |
| ANTI-TFS-002 | azurerm resource detected — use azapi_resource with the corresponding ARM resource type instead (e.g., Microsoft.Authorization/roleAssignments@2022-04-01).<br /><br />Triggers on: `azurerm_role_assignment`, `azurerm_monitor_metric_alert`, `azurerm_storage_management_policy`, `azurerm_key_vault_secret`, `azurerm_monitor_diagnostic_setting`<br />Exempted by: `# do not use azurerm`, `never use azurerm` | _all agents_ |
| ANTI-TFS-003 | random provider detected — use Terraform built-in functions (e.g., substr(md5("seed"), 0, 8)) instead of the random provider.<br /><br />Triggers on: `source  = "hashicorp/random"`, `source = "hashicorp/random"`, `provider "random"`, `random_string`, `random_id`<br />Exempted by: `# do not use random` | _all agents_ |
| ANTI-TFS-004 | azapi v1.x version detected — use ~> 2.8.0 or later. v1.x has different tag placement and output access semantics that are incompatible with v2.x patterns.<br /><br />Triggers on: `~> 1.15`, `~> 1.14`, `~> 1.13`, `~> 1.12`, `~> 1.11` | _all agents_ |
| ANTI-TFS-005 | Non-deterministic uuid() detected — use uuidv5() with deterministic seeds (resource ID + principal ID + role ID) to ensure idempotent plans.<br /><br />Triggers on: `uuid()`<br />Exempted by: `uuidv5`, `# never use uuid`, `do not use uuid` | _all agents_ |
| ANTI-TFS-006 | jsondecode() on azapi_resource output detected — in azapi v2.x, output is already a parsed object. Access directly via .output.properties.PropertyName.<br /><br />Triggers on: `jsondecode(azapi_resource.`, `jsondecode( azapi_resource.`<br />Exempted by: `# jsondecode is for v1.x` | _all agents_ |
| ANTI-TFS-007 | .output.properties referenced but no response_export_values declaration found in this file. Add response_export_values = ["*"] to the azapi_resource whose output properties are being referenced.<br /><br />Triggers on: `.output.properties.`<br />Exempted by: `response_export_values` | _all agents_ |

### ANTI-TFS-001

azurerm provider declared — use hashicorp/azapi for all Azure resources. The only allowed provider is hashicorp/azapi.

**Triggers on**:

- `source  = "hashicorp/azurerm"`
- `source = "hashicorp/azurerm"`
- `provider "azurerm"`

**Exempted by**:

- `# do not use azurerm`
- `# never use azurerm`
- `never declare the azurerm`

**Correct patterns**:

- `source = "hashicorp/azapi"`

---

### ANTI-TFS-002

azurerm resource detected — use azapi_resource with the corresponding ARM resource type instead (e.g., Microsoft.Authorization/roleAssignments@2022-04-01).

**Triggers on**:

- `azurerm_role_assignment`
- `azurerm_monitor_metric_alert`
- `azurerm_storage_management_policy`
- `azurerm_key_vault_secret`
- `azurerm_monitor_diagnostic_setting`

**Exempted by**:

- `# do not use azurerm`
- `never use azurerm`

**Correct patterns**:

- `Microsoft.Authorization/roleAssignments@`
- `Microsoft.Insights/diagnosticSettings@`

---

### ANTI-TFS-003

random provider detected — use Terraform built-in functions (e.g., substr(md5("seed"), 0, 8)) instead of the random provider.

**Triggers on**:

- `source  = "hashicorp/random"`
- `source = "hashicorp/random"`
- `provider "random"`
- `random_string`
- `random_id`
- `random_pet`

**Exempted by**:

- `# do not use random`

**Correct patterns**:

- `substr(md5("`

---

### ANTI-TFS-004

azapi v1.x version detected — use ~> 2.8.0 or later. v1.x has different tag placement and output access semantics that are incompatible with v2.x patterns.

**Triggers on**:

- `~> 1.15`
- `~> 1.14`
- `~> 1.13`
- `~> 1.12`
- `~> 1.11`
- `~> 1.10`

**Correct patterns**:

- `~> 2.8`
- `~> 2.`

---

### ANTI-TFS-005

Non-deterministic uuid() detected — use uuidv5() with deterministic seeds (resource ID + principal ID + role ID) to ensure idempotent plans.

**Triggers on**:

- `uuid()`

**Exempted by**:

- `uuidv5`
- `# never use uuid`
- `do not use uuid`

**Correct patterns**:

- `uuidv5("6ba7b811-9dad-11d1-80b4-00c04fd430c8"`

---

### ANTI-TFS-006

jsondecode() on azapi_resource output detected — in azapi v2.x, output is already a parsed object. Access directly via .output.properties.PropertyName.

**Triggers on**:

- `jsondecode(azapi_resource.`
- `jsondecode( azapi_resource.`

**Exempted by**:

- `# jsondecode is for v1.x`

**Correct patterns**:

- `.output.properties.`

---

### ANTI-TFS-007

.output.properties referenced but no response_export_values declaration found in this file. Add response_export_values = ["*"] to the azapi_resource whose output properties are being referenced.

**Triggers on**:

- `.output.properties.`

**Exempted by**:

- `response_export_values`

**Correct patterns**:

- `response_export_values = ["*"]`

---
