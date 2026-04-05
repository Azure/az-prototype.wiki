# Bicep Structure
Bicep file structure, module conventions, and deployment script patterns

**Domain:** `bicep_structure`

<hr />

### Checks (7)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#ANTI-BCS-001">ANTI-BCS-001</a></td><td>Inline resource detected — use module references (module <name> './modules/<service>.bicep') for all resources.</td></tr>
<tr><td><a href="#ANTI-BCS-002">ANTI-BCS-002</a></td><td>listKeys()/listSas() detected — use managed identity with RBAC role assignments instead.</td></tr>
<tr><td><a href="#ANTI-BCS-003">ANTI-BCS-003</a></td><td>Hardcoded resource name detected — use variables or parameters for resource naming.</td></tr>
<tr><td><a href="#ANTI-BCS-004">ANTI-BCS-004</a></td><td>Bicep parameter missing @description decorator — add @description() to all parameters.</td></tr>
<tr><td><a href="#ANTI-BCS-005">ANTI-BCS-005</a></td><td>Bicep module missing output declarations — add outputs for resources consumed by downstream modules.</td></tr>
<tr><td><a href="#ANTI-BCS-006">ANTI-BCS-006</a></td><td>Deployment script missing error handling — add set -euo pipefail.</td></tr>
<tr><td><a href="#ANTI-BCS-007">ANTI-BCS-007</a></td><td>Outdated API version detected — use 2023 or 2024 API versions.</td></tr>
</tbody>
</table>

<hr />

## ANTI-BCS-001
Inline resource detected — use module references (module <name> './modules/<service>.bicep') for all resources.

**Rationale:** Inline resources in main.bicep create monolithic templates that are hard to test, reuse, and review.  
**Agents:** `bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'resource '</li></ul></td><td><ul><li>'module identity './modules/identity.bicep''</li><li>'module monitoring './modules/monitoring.bicep''</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-BCS-002
listKeys()/listSas() detected — use managed identity with RBAC role assignments instead.

**Rationale:** listKeys() exposes secrets in ARM deployment outputs and template history; managed identity with RBAC avoids secret exposure entirely.  
**Agents:** `bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'listKeys('</li><li>'listAccountSas('</li><li>'listServiceSas('</li></ul></td><td><ul><li>'Microsoft.ManagedIdentity/userAssignedIdentities'</li><li>'identity: { type: 'UserAssigned' }'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-BCS-003
Hardcoded resource name detected — use variables or parameters for resource naming.

**Rationale:** Hardcoded resource names prevent reuse across environments and violate naming convention standards.  
**Agents:** `bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'name: ''</li></ul></td><td><ul><li>'var storageAccountName = '${prefix}-st-${suffix}''</li><li>'name: storageAccountName'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-BCS-004
Bicep parameter missing @description decorator — add @description() to all parameters.

**Rationale:** Missing parameter descriptions make templates harder to use and prevent proper validation during deployment review.  
**Agents:** `bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'param '</li></ul></td><td><ul><li>'@description('The Azure region for all resources')'</li><li>'param location string'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-BCS-005
Bicep module missing output declarations — add outputs for resources consumed by downstream modules.

**Rationale:** Missing outputs prevent downstream modules from referencing this module's resources, breaking the deployment chain.  
**Agents:** `bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'module '</li></ul></td><td><ul><li>'output storageAccountId string = storage.outputs.id'</li><li>'output identityPrincipalId string = identity.outputs.principalId'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-BCS-006
Deployment script missing error handling — add set -euo pipefail.

**Rationale:** Deployment scripts without error handling silently continue after failures, leading to partial and inconsistent deployments.  
**Agents:** `bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'az deployment group create'</li></ul></td><td><ul><li>'set -euo pipefail'</li><li>'#!/bin/bash'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-BCS-007
Outdated API version detected — use 2023 or 2024 API versions.

**Rationale:** Old API versions miss security features, property changes, and may be deprecated by Azure.  
**Agents:** `bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'@2021-'</li><li>'@2020-'</li><li>'@2019-'</li></ul></td><td><ul><li>'@2023-'</li><li>'@2024-'</li></ul></td></tr>
</tbody>
</table>

<hr />
