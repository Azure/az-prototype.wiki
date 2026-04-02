# Authentication

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Authentication method and RBAC assignment detection

**4 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-AUTH-001 | SQL authentication with username/password detected — use Microsoft Entra (Azure AD) authentication with managed identity.<br /><br />Triggers on: `sql authentication`, `username/password`, `sql_login`, `administrator_login_password`<br />Exempted by: `do not use sql authentication`, `avoid sql authentication`, `entra authentication` | _all agents_ |
| ANTI-AUTH-002 | Key Vault access policies detected — use enable_rbac_authorization = true with role assignments instead.<br /><br />Triggers on: `access_policy {`, `access_policy =`, `access policies`<br />Exempted by: `do not use access policies`, `avoid access policies`, `rbac_authorization` | _all agents_ |
| ANTI-AUTH-003 | Broad role assignment detected (Owner/Contributor at subscription/RG scope) -- use the most specific built-in role at the narrowest scope.<br /><br />Triggers on: `"owner"`, `"contributor"`<br />Exempted by: `storage blob data`, `key vault secrets`, `key vault crypto`, `cosmos db account`, `cosmos db data` | _all agents_ |
| ANTI-AUTH-004 | Key Vault stage has Secrets User RBAC but is missing Crypto User role (GUID: 12338af0-0e69-4776-bea7-57ae8d297424). Both roles are required per policy AZ-KV-002.<br /><br />Triggers on: `key vault secrets user`<br />Exempted by: `key vault crypto user` | _all agents_ |

### ANTI-AUTH-001

SQL authentication with username/password detected — use Microsoft Entra (Azure AD) authentication with managed identity.

**Triggers on**:

- `sql authentication`
- `username/password`
- `sql_login`
- `administrator_login_password`

**Exempted by**:

- `do not use sql authentication`
- `avoid sql authentication`
- `entra authentication`

**Correct patterns**:

- `azureADOnlyAuthentication = true`
- `azuread_authentication_only = true`
- `# Use Microsoft Entra authentication with managed identity`

---

### ANTI-AUTH-002

Key Vault access policies detected — use enable_rbac_authorization = true with role assignments instead.

**Triggers on**:

- `access_policy {`
- `access_policy =`
- `access policies`

**Exempted by**:

- `do not use access policies`
- `avoid access policies`
- `rbac_authorization`

**Correct patterns**:

- `enable_rbac_authorization = true`
- `enableRbacAuthorization = true`
- `azurerm_role_assignment`

---

### ANTI-AUTH-003

Broad role assignment detected (Owner/Contributor at subscription/RG scope) -- use the most specific built-in role at the narrowest scope.

**Triggers on**:

- `"owner"`
- `"contributor"`

**Exempted by**:

- `storage blob data`
- `key vault secrets`
- `key vault crypto`
- `cosmos db account`
- `cosmos db data`
- `signalr service owner`
- `service bus data`
- `redis cache contributor`
- `acrpull`
- `acrpush`
- `monitoring reader`
- `log analytics reader`

**Correct patterns**:

- `"Reader"`
- `"Storage Blob Data Contributor"`
- `"Key Vault Secrets User"`
- `"Cosmos DB Account Reader Role"`
- `# Use the most specific built-in role at the narrowest scope`

---

### ANTI-AUTH-004

Key Vault stage has Secrets User RBAC but is missing Crypto User role (GUID: 12338af0-0e69-4776-bea7-57ae8d297424). Both roles are required per policy AZ-KV-002.

**Triggers on**:

- `key vault secrets user`

**Exempted by**:

- `key vault crypto user`

**Correct patterns**:

- `Key Vault Secrets User`
- `Key Vault Crypto User`
- `# Both Secrets User AND Crypto User roles are required`

---
