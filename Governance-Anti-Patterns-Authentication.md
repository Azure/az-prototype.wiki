# Authentication
Authentication method detection — ensures managed identity and Entra ID are used

**Domain:** `authentication`

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#ANTI-AUTH-001">ANTI-AUTH-001</a></td><td>SQL authentication with username/password detected — use Microsoft Entra (Azure AD) authentication with managed identity.</td></tr>
<tr><td><a href="#ANTI-AUTH-002">ANTI-AUTH-002</a></td><td>Key Vault using access policies — switch to RBAC authorization model (enableRbacAuthorization = true).</td></tr>
<tr><td><a href="#ANTI-AUTH-003">ANTI-AUTH-003</a></td><td>SAS token detected — use managed identity with appropriate RBAC role instead.</td></tr>
<tr><td><a href="#ANTI-AUTH-004">ANTI-AUTH-004</a></td><td>Cosmos DB local authentication detected — disable local auth and use Entra RBAC with sqlRoleAssignments.</td></tr>
</tbody>
</table>

<hr />

## ANTI-AUTH-001
SQL authentication with username/password detected — use Microsoft Entra (Azure AD) authentication with managed identity.

**Rationale:** SQL authentication with passwords is vulnerable to brute force attacks and cannot be audited through Entra ID conditional access.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Sql/servers</li></ul></td><td><ul><li>'sql authentication'</li><li>'username/password'</li><li>'sql_login'</li><li>'administrator_login_password'</li></ul></td><td><ul><li>'azureADOnlyAuthentication = true'</li><li>'# Use Microsoft Entra authentication with managed identity'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-AUTH-002
Key Vault using access policies — switch to RBAC authorization model (enableRbacAuthorization = true).

**Rationale:** Access policies provide coarse-grained control and cannot leverage Entra ID conditional access, PIM, or per-identity audit trails.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.KeyVault/vaults</li></ul></td><td><ul><li>'access_policy {'</li><li>'access_policy ='</li><li>'access policies'</li></ul></td><td><ul><li>'enableRbacAuthorization = true'</li><li>'# Use RBAC authorization model, not access policies'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-AUTH-003
SAS token detected — use managed identity with appropriate RBAC role instead.

**Rationale:** SAS tokens are time-limited shared secrets that cannot be revoked individually and bypass RBAC audit trails.  
**Agents:** `terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Storage/storageAccounts</li><li>Microsoft.ServiceBus/namespaces</li><li>Microsoft.EventHub/namespaces</li></ul></td><td><ul><li>'shared_access_policy'</li><li>'sas_token'</li><li>'sas_policy'</li><li>'generate_sas'</li><li>'listAccountSas'</li><li>'listServiceSas'</li><li>'SharedAccessSignature'</li></ul></td><td><ul><li>'# Use managed identity with RBAC role assignment'</li><li>'DefaultAzureCredential()'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-AUTH-004
Cosmos DB local authentication detected — disable local auth and use Entra RBAC with sqlRoleAssignments.

**Rationale:** Cosmos DB key authentication uses shared master keys that grant full access — Entra RBAC provides per-identity scoping and audit.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.DocumentDB/databaseAccounts</li></ul></td><td><ul><li>'primary_key'</li><li>'primary_readonly_key'</li><li>'listKeys('</li><li>'AccountKey='</li></ul></td><td><ul><li>'disableLocalAuth = true'</li><li>'# Use Microsoft.DocumentDB/databaseAccounts/sqlRoleAssignments for data-plane RBAC'</li></ul></td></tr>
</tbody>
</table>

<hr />
