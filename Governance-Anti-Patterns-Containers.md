# Containers

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Container Apps, ACR, and container runtime configuration detection

**3 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-CONT-001 | Secrets in environment variables detected — use Key Vault references with managed identity instead.<br /><br />Triggers on: `environment_variable`, `env_var`<br />Exempted by: `key vault`, `keyvault`, `managed identity`, `secret_ref`, `secretref` | _all agents_ |
| ANTI-CONT-002 | Container registry admin credentials detected — use managed identity with AcrPull role assignment.<br /><br />Triggers on: `admin_user_enabled = true`, `acrpush`<br />Exempted by: `managed identity`, `acrpull` | _all agents_ |
| ANTI-CONT-003 | Container App uses SystemAssigned identity only, but ACR pull requires a User-Assigned Managed Identity (UAMI) attached in the identity block. Use type = "SystemAssigned, UserAssigned" and attach the UAMI in userAssignedIdentities. Otherwise, ACR image pull will fail.<br /><br />Triggers on: `type = "SystemAssigned"`<br />Exempted by: `userassignedidentities`, `systemassigned, userassigned` | _all agents_ |

### ANTI-CONT-001

Secrets in environment variables detected — use Key Vault references with managed identity instead.

**Triggers on**:

- `environment_variable`
- `env_var`

**Exempted by**:

- `key vault`
- `keyvault`
- `managed identity`
- `secret_ref`
- `secretref`

**Correct patterns**:

- `secret_ref`
- `secretRef`
- `# Use Key Vault references with managed identity`
- `keyVaultUrl`

---

### ANTI-CONT-002

Container registry admin credentials detected — use managed identity with AcrPull role assignment.

**Triggers on**:

- `admin_user_enabled = true`
- `acrpush`

**Exempted by**:

- `managed identity`
- `acrpull`

**Correct patterns**:

- `admin_user_enabled = false`
- `adminUserEnabled = false`
- `"AcrPull"`
- `# Use managed identity with AcrPull role assignment`

---

### ANTI-CONT-003

Container App uses SystemAssigned identity only, but ACR pull requires a User-Assigned Managed Identity (UAMI) attached in the identity block. Use type = "SystemAssigned, UserAssigned" and attach the UAMI in userAssignedIdentities. Otherwise, ACR image pull will fail.

**Triggers on**:

- `type = "SystemAssigned"`

**Exempted by**:

- `userassignedidentities`
- `systemassigned, userassigned`

**Correct patterns**:

- `type = "SystemAssigned, UserAssigned"`
- `identity.userAssignedIdentities`

---
