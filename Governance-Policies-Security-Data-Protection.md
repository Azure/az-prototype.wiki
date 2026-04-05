# Data Protection
Governance policies for Data Protection

**Domain:** `security`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Key Vault reference in Container Apps</td><td>Reference a Key Vault secret from Container App environment variable</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not hardcode secrets, API keys, or connection strings in application code or config files</td><td>Use Key Vault references or managed identity for credential-free access</td></tr>
<tr><td>Do not disable TDE or encryption at rest on any data service</td><td>Leave default encryption settings enabled; use customer-managed keys only if required</td></tr>
</tbody>
</table>

### References

- [Azure encryption at rest overview](https://learn.microsoft.com/azure/security/fundamentals/encryption-atrest)
- [Key Vault references for App Service](https://learn.microsoft.com/azure/app-service/app-service-key-vault-references)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-SEC-DP-001">WAF-SEC-DP-001</a></td><td>Required</td><td>Enable encryption at rest for all data services (TDE, SSE, or service-managed keys)</td></tr>
<tr><td><a href="#WAF-SEC-DP-002">WAF-SEC-DP-002</a></td><td>Required</td><td>Enforce TLS 1.2+ for all data-in-transit connections</td></tr>
<tr><td><a href="#WAF-SEC-DP-003">WAF-SEC-DP-003</a></td><td>Recommended</td><td>Store application secrets and connection configuration in Azure Key Vault, not in code or environment variables</td></tr>
<tr><td><a href="#WAF-SEC-DP-004">WAF-SEC-DP-004</a></td><td>Recommended</td><td>Use Azure Key Vault references in App Service and Container Apps configuration instead of plaintext secrets</td></tr>
</tbody>
</table>

<hr />

## WAF-SEC-DP-001
Enable encryption at rest for all data services (TDE, SSE, or service-managed keys)

**Severity:** Required  
**Rationale:** Encryption at rest is enabled by default on most Azure services; ensure it is not disabled  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.KeyVault/vaults
- Microsoft.Cache/redis
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.DBforMySQL/flexibleServers
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Search/searchServices
- Microsoft.CognitiveServices/accounts

<hr />

## WAF-SEC-DP-002
Enforce TLS 1.2+ for all data-in-transit connections

**Severity:** Required  
**Rationale:** Older TLS versions have known vulnerabilities  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.KeyVault/vaults
- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.Cache/redis
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.DBforMySQL/flexibleServers
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Search/searchServices
- Microsoft.CognitiveServices/accounts
- Microsoft.ContainerRegistry/registries

<hr />

## WAF-SEC-DP-003
Store application secrets and connection configuration in Azure Key Vault, not in code or environment variables

**Severity:** Recommended  
**Rationale:** Key Vault provides auditing, rotation support, and access control for secrets  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.KeyVault/vaults
- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.Cache/redis
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.DBforMySQL/flexibleServers
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.CognitiveServices/accounts

<hr />

## WAF-SEC-DP-004
Use Azure Key Vault references in App Service and Container Apps configuration instead of plaintext secrets

**Severity:** Recommended  
**Rationale:** Key Vault references are resolved at runtime, avoiding secret sprawl  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.KeyVault/vaults
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.Cache/redis
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.CognitiveServices/accounts

<hr />
