# Bicep Structure

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Bicep file structure, module conventions, and deployment script patterns

**Applies to**: `bicep`

**7 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-BCS-001 | Bicep resources defined inline in main.bicep instead of in modules. Use module references (module <name> './modules/<service>.bicep') for all resources.<br /><br />Triggers on: `resource `<br />Exempted by: `module `, `modules/`, `existing` | _all agents_ |
| ANTI-BCS-002 | listKeys() or listSas() detected — use managed identity with RBAC role assignments instead of extracting keys or SAS tokens.<br /><br />Triggers on: `listKeys(`, `listAccountSas(`, `listServiceSas(`<br />Exempted by: `Microsoft.ManagedIdentity/userAssignedIdentities`, `managedIdentity`, `identity: {` | _all agents_ |
| ANTI-BCS-003 | Hardcoded resource name detected — use variables with a consistent naming pattern (e.g., var resourceName = '${prefix}-${type}-${suffix}').<br /><br />Triggers on: `name: '`<br />Exempted by: `name: '${'`, `name: resourceName`, `name: storageAccountName`, `var resourceName =`, `var storageAccountName =` | _all agents_ |
| ANTI-BCS-004 | Parameter missing @description decorator — all parameters must have @description decorators for documentation and discoverability.<br /><br />Triggers on: `param `<br />Exempted by: `@description(`, `@Description(` | _all agents_ |
| ANTI-BCS-005 | Modules referenced but no outputs declared — main.bicep must output all resource IDs, endpoints, and principal IDs from module outputs.<br /><br />Triggers on: `module `<br />Exempted by: `output ` | _all agents_ |
| ANTI-BCS-006 | deploy.sh missing error handling — script must start with set -euo pipefail for safe execution.<br /><br />Triggers on: `az deployment group create`<br />Exempted by: `set -euo pipefail`, `set -e` | _all agents_ |
| ANTI-BCS-007 | Outdated API version detected — use API versions from 2023 or later for current resource type definitions and feature support.<br /><br />Triggers on: `@2021-`, `@2020-`, `@2019-` | _all agents_ |

### ANTI-BCS-001

Bicep resources defined inline in main.bicep instead of in modules. Use module references (module <name> './modules/<service>.bicep') for all resources.

**Triggers on**:

- `resource `

**Exempted by**:

- `module `
- `modules/`
- `existing`

**Correct patterns**:

- `module identity './modules/identity.bicep'`
- `module monitoring './modules/monitoring.bicep'`

---

### ANTI-BCS-002

listKeys() or listSas() detected — use managed identity with RBAC role assignments instead of extracting keys or SAS tokens.

**Triggers on**:

- `listKeys(`
- `listAccountSas(`
- `listServiceSas(`

**Exempted by**:

- `Microsoft.ManagedIdentity/userAssignedIdentities`
- `managedIdentity`
- `identity: {`

**Correct patterns**:

- `Microsoft.ManagedIdentity/userAssignedIdentities`
- `identity: { type: 'UserAssigned' }`

---

### ANTI-BCS-003

Hardcoded resource name detected — use variables with a consistent naming pattern (e.g., var resourceName = '${prefix}-${type}-${suffix}').

**Triggers on**:

- `name: '`

**Exempted by**:

- `name: '${'`
- `name: resourceName`
- `name: storageAccountName`
- `var resourceName =`
- `var storageAccountName =`

**Correct patterns**:

- `var storageAccountName = '${prefix}-st-${suffix}'`
- `name: storageAccountName`

---

### ANTI-BCS-004

Parameter missing @description decorator — all parameters must have @description decorators for documentation and discoverability.

**Triggers on**:

- `param `

**Exempted by**:

- `@description(`
- `@Description(`

**Correct patterns**:

- `@description('The Azure region for all resources')`
- `param location string`

---

### ANTI-BCS-005

Modules referenced but no outputs declared — main.bicep must output all resource IDs, endpoints, and principal IDs from module outputs.

**Triggers on**:

- `module `

**Exempted by**:

- `output `

**Correct patterns**:

- `output storageAccountId string = storage.outputs.id`
- `output identityPrincipalId string = identity.outputs.principalId`

---

### ANTI-BCS-006

deploy.sh missing error handling — script must start with set -euo pipefail for safe execution.

**Triggers on**:

- `az deployment group create`

**Exempted by**:

- `set -euo pipefail`
- `set -e`

**Correct patterns**:

- `set -euo pipefail`
- `#!/bin/bash`

---

### ANTI-BCS-007

Outdated API version detected — use API versions from 2023 or later for current resource type definitions and feature support.

**Triggers on**:

- `@2021-`
- `@2020-`
- `@2019-`

**Correct patterns**:

- `@2023-`
- `@2024-`

---
