# Storage

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Storage account, Cosmos DB, and data service configuration detection

**2 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-STOR-001 | Account-level key access detected — use Microsoft Entra RBAC with managed identity instead.<br /><br />Triggers on: `account-level keys`, `account_key_enabled`, `shared_key_access = true`<br />Exempted by: `do not use account-level keys`, `disable shared key` | _all agents_ |
| ANTI-STOR-002 | Public blob access enabled — disable public access and use SAS tokens or managed identity.<br /><br />Triggers on: `allow_blob_public_access = true`, `public_access = "blob"`, `public_access = "container"` | _all agents_ |

### ANTI-STOR-001

Account-level key access detected — use Microsoft Entra RBAC with managed identity instead.

**Triggers on**:

- `account-level keys`
- `account_key_enabled`
- `shared_key_access = true`

**Exempted by**:

- `do not use account-level keys`
- `disable shared key`

**Correct patterns**:

- `shared_access_key_enabled = false`
- `allowSharedKeyAccess = false`
- `# Use Microsoft Entra RBAC with managed identity`

---

### ANTI-STOR-002

Public blob access enabled — disable public access and use SAS tokens or managed identity.

**Triggers on**:

- `allow_blob_public_access = true`
- `public_access = "blob"`
- `public_access = "container"`

**Correct patterns**:

- `allow_blob_public_access = false`
- `allowBlobPublicAccess = false`
- `public_access = "none"`

---
