# Security
Credentials, secrets, and insecure configuration detection

**Domain:** `security`

<hr />

### Checks (7)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#ANTI-SEC-001">ANTI-SEC-001</a></td><td>Possible credential/secret in output — use managed identity instead of connection strings or keys.</td></tr>
<tr><td><a href="#ANTI-SEC-002">ANTI-SEC-002</a></td><td>Admin credentials detected — disable admin user and use managed identity with AcrPull role assignment.</td></tr>
<tr><td><a href="#ANTI-SEC-003">ANTI-SEC-003</a></td><td>Possible hardcoded value detected — externalize to Key Vault or use variables.</td></tr>
<tr><td><a href="#ANTI-SEC-004">ANTI-SEC-004</a></td><td>Encryption at rest is disabled — enable TDE for SQL, SSE for Storage.</td></tr>
<tr><td><a href="#ANTI-SEC-005">ANTI-SEC-005</a></td><td>Sensitive value in Terraform output — remove the output or add sensitive = true.</td></tr>
<tr><td><a href="#ANTI-SEC-006">ANTI-SEC-006</a></td><td>Deprecated sensitive output detected — remove the output entirely instead of adding a warning comment.</td></tr>
<tr><td><a href="#ANTI-SEC-007">ANTI-SEC-007</a></td><td>Overprivileged role assignment detected — use the most specific built-in role at the narrowest scope.</td></tr>
</tbody>
</table>

<hr />

## ANTI-SEC-001
Possible credential/secret in output — use managed identity instead of connection strings or keys.

**Rationale:** Connection strings and access keys are shared secrets that cannot be scoped to specific identities, automatically rotated, or audited through Entra ID.  
**Agents:** `terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'connection_string'</li><li>'connectionstring'</li><li>'access_key'</li><li>'accesskey'</li><li>'account_key'</li><li>'accountkey'</li><li>'shared_access_key'</li><li>'client_secret'</li><li>'password ='</li><li>'password="'</li><li>'password=''</li></ul></td><td><ul><li>'# Use managed identity via DefaultAzureCredential'</li><li>'Microsoft.ManagedIdentity/userAssignedIdentities'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-SEC-002
Admin credentials detected — disable admin user and use managed identity with AcrPull role assignment.

**Rationale:** Admin credentials are shared secrets that cannot be scoped per-service and bypass RBAC audit trails.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.ContainerRegistry/registries</li></ul></td><td><ul><li>'admin_enabled = true'</li><li>'admin_username'</li><li>'admin_password'</li><li>'adminUserEnabled = true'</li></ul></td><td><ul><li>'admin_enabled = false'</li><li>'adminUserEnabled = false'</li><li>'# Use managed identity with AcrPull role assignment'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-SEC-003
Possible hardcoded value detected — externalize to Key Vault or use variables.

**Rationale:** Hardcoded values in code cannot be rotated and are permanently exposed in source control history.  
**Agents:** `terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'hardcoded'</li><li>'hard-coded'</li><li>'hard coded'</li></ul></td><td><ul><li>'# Externalize secrets to Key Vault or use managed identity'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-SEC-004
Encryption at rest is disabled — enable TDE for SQL, SSE for Storage.

**Rationale:** Disabled encryption exposes data if storage media is compromised or improperly decommissioned.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Sql/servers</li><li>Microsoft.Sql/servers/databases</li><li>Microsoft.Storage/storageAccounts</li><li>Microsoft.DocumentDB/databaseAccounts</li></ul></td><td><ul><li>'disable_tde'</li><li>'transparent_data_encryption = false'</li><li>'encryption_at_rest = false'</li></ul></td><td><ul><li>'transparent_data_encryption = true'</li><li>'transparentDataEncryption = "Enabled"'</li><li>'encryption_at_rest = true'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-SEC-005
Sensitive value in Terraform output — remove the output or add sensitive = true.

**Rationale:** Terraform outputs are stored in plaintext state files — sensitive values are visible to anyone with state access.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'output "cosmos_account_primary_key"'</li><li>'output "cosmos_primary_key"'</li><li>'output "cosmos_connection_strings"'</li><li>'output "primary_key"'</li><li>'output "primary_connection_string"'</li><li>'output "secondary_key"'</li><li>'output "storage_account_key"'</li><li>'output "storage_primary_key"'</li><li>'output "sql_admin_password"'</li></ul></td><td><ul><li>'# Remove sensitive outputs — use managed identity for service-to-service auth'</li><li>'output "resource_id"'</li><li>'output "principal_id"'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-SEC-006
Deprecated sensitive output detected — remove the output entirely instead of adding a warning comment.

**Rationale:** Outputs marked with "DO NOT USE" or "DEPRECATED" should be removed entirely, not left with warnings.  
**Agents:** `terraform-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'DO NOT USE - use managed identity'</li><li>'DEPRECATED: Use managed identity'</li><li>'WARNING: Do not use'</li></ul></td><td><ul><li>'# Remove this output entirely — do not emit sensitive values'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-SEC-007
Overprivileged role assignment detected — use the most specific built-in role at the narrowest scope.

**Rationale:** Owner and Contributor roles grant full control — service identities should use the most specific data-plane role at the narrowest scope.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Authorization/roleAssignments</li></ul></td><td><ul><li>'"Owner"'</li><li>'"Contributor"'</li></ul></td><td><ul><li>'"Storage Blob Data Contributor"'</li><li>'"Key Vault Secrets User"'</li><li>'# Use the most specific built-in role at the narrowest scope'</li></ul></td></tr>
</tbody>
</table>

<hr />
