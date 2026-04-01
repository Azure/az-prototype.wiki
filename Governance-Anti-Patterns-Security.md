# Security

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Credentials, secrets, and insecure configuration detection

**6 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-SEC-001 | Possible credential/secret in output — use managed identity instead of connection strings or keys.<br /><br />Triggers on: `connection_string`, `connectionstring`, `access_key`, `accesskey`, `account_key`<br />Exempted by: `applicationinsights_connection_string`, `appinsights_connection_string`, `application_insights_connection_string`, `appinsights_connectionstring`, `.properties.connectionstring` | _all agents_ |
| ANTI-SEC-002 | Admin credentials detected — use managed identity or RBAC-based authentication instead.<br /><br />Triggers on: `admin_enabled = true`, `admin_username`, `admin_password` | _all agents_ |
| ANTI-SEC-003 | Possible hard-coded value detected — externalize secrets to Key Vault or use managed identity.<br /><br />Triggers on: `hardcoded`, `hard-coded`, `hard coded`<br />Exempted by: `do not hardcode`, `avoid hardcod`, `never hardcode`, `don't hardcode`, `possible hard-coded value detected` | _all agents_ |
| ANTI-SEC-004 | Encryption at rest appears disabled — leave default encryption enabled on all data services.<br /><br />Triggers on: `disable_tde`, `transparent_data_encryption = false`, `encryption_at_rest = false` | _all agents_ |
| ANTI-SEC-005 | Sensitive value exposed as Terraform output — remove this output entirely. Use managed identity instead of keys.<br /><br />Triggers on: `output "cosmos_account_primary_key"`, `output "cosmos_primary_key"`, `output "cosmos_connection_strings"`, `output "primary_key"`, `output "primary_connection_string"`<br />Exempted by: `deprecated`, `do not use` | _all agents_ |
| ANTI-SEC-006 | Output marked as 'do not use' should be removed entirely, not left with a warning. Omit sensitive outputs.<br /><br />Triggers on: `DO NOT USE - use managed identity`, `DEPRECATED: Use managed identity`, `WARNING: Do not use` | _all agents_ |

### ANTI-SEC-001

Possible credential/secret in output — use managed identity instead of connection strings or keys.

**Triggers on**:

- `connection_string`
- `connectionstring`
- `access_key`
- `accesskey`
- `account_key`
- `accountkey`
- `shared_access_key`
- `client_secret`
- `password =`
- `password="`
- `password='`

**Exempted by**:

- `applicationinsights_connection_string`
- `appinsights_connection_string`
- `application_insights_connection_string`
- `appinsights_connectionstring`
- `.properties.connectionstring`
- `connection_string_for_`
- `instrumentation`

**Correct patterns**:

- `# Use managed identity via DefaultAzureCredential`
- `azurerm_user_assigned_identity`
- `Microsoft.ManagedIdentity/userAssignedIdentities`

---

### ANTI-SEC-002

Admin credentials detected — use managed identity or RBAC-based authentication instead.

**Triggers on**:

- `admin_enabled = true`
- `admin_username`
- `admin_password`

**Correct patterns**:

- `admin_enabled = false`
- `adminUserEnabled = false`
- `# Use managed identity with RBAC role assignment`

---

### ANTI-SEC-003

Possible hard-coded value detected — externalize secrets to Key Vault or use managed identity.

**Triggers on**:

- `hardcoded`
- `hard-coded`
- `hard coded`

**Exempted by**:

- `do not hardcode`
- `avoid hardcod`
- `never hardcode`
- `don't hardcode`
- `possible hard-coded value detected`
- `rather than hardcoded`
- `instead of hardcod`

**Correct patterns**:

- `# Externalize secrets to Key Vault or use managed identity`
- `azurerm_key_vault_secret`
- `Microsoft.KeyVault/vaults/secrets`

---

### ANTI-SEC-004

Encryption at rest appears disabled — leave default encryption enabled on all data services.

**Triggers on**:

- `disable_tde`
- `transparent_data_encryption = false`
- `encryption_at_rest = false`

**Correct patterns**:

- `transparent_data_encryption = true`
- `encryption_at_rest = true`
- `transparentDataEncryption = "Enabled"`

---

### ANTI-SEC-005

Sensitive value exposed as Terraform output — remove this output entirely. Use managed identity instead of keys.

**Triggers on**:

- `output "cosmos_account_primary_key"`
- `output "cosmos_primary_key"`
- `output "cosmos_connection_strings"`
- `output "primary_key"`
- `output "primary_connection_string"`
- `output "secondary_key"`
- `output "storage_account_key"`
- `output "storage_primary_key"`
- `output "sql_admin_password"`

**Exempted by**:

- `deprecated`
- `do not use`

**Correct patterns**:

- `# Remove sensitive outputs — use managed identity for service-to-service auth`
- `output "resource_id"`
- `output "resource_name"`
- `output "principal_id"`

---

### ANTI-SEC-006

Output marked as 'do not use' should be removed entirely, not left with a warning. Omit sensitive outputs.

**Triggers on**:

- `DO NOT USE - use managed identity`
- `DEPRECATED: Use managed identity`
- `WARNING: Do not use`

**Correct patterns**:

- `# Remove this output entirely — do not emit sensitive values`

---
