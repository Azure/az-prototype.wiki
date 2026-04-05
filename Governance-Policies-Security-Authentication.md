# Authentication
Governance policies for Authentication

**Domain:** `security`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Managed identity for service-to-service</td><td>Use managed identity to avoid storing credentials</td></tr>
<tr><td>Key Vault for external secrets</td><td>Store third-party API keys or connection strings in Key Vault</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not embed API keys or passwords in application source code</td><td>Use managed identity for Azure services or Key Vault for external secrets</td></tr>
<tr><td>Do not assign Owner or Contributor roles at subscription or resource group scope</td><td>Use the most specific built-in role at the narrowest scope possible</td></tr>
</tbody>
</table>

### References

- [Azure RBAC best practices](https://learn.microsoft.com/azure/role-based-access-control/best-practices)
- [DefaultAzureCredential overview](https://learn.microsoft.com/python/api/azure-identity/azure.identity.defaultazurecredential)

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-SEC-AUTH-001">WAF-SEC-AUTH-001</a></td><td>Required</td><td>Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables</td></tr>
<tr><td><a href="#WAF-SEC-AUTH-002">WAF-SEC-AUTH-002</a></td><td>Recommended</td><td>Assign least-privilege RBAC roles for all service principals and user accounts</td></tr>
<tr><td><a href="#WAF-SEC-AUTH-003">WAF-SEC-AUTH-003</a></td><td>Recommended</td><td>Prefer app registrations with scoped permissions over shared API keys for client authentication</td></tr>
</tbody>
</table>

<hr />

## WAF-SEC-AUTH-001
Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables

**Severity:** Required  
**Rationale:** Hardcoded secrets leak through source control, logs, and error messages  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.ApiManagement/service
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.KeyVault/vaults
- Microsoft.Cache/redis
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.DBforMySQL/flexibleServers
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.CognitiveServices/accounts
- Microsoft.Search/searchServices
- Microsoft.ContainerRegistry/registries
- Microsoft.ContainerService/managedClusters

<hr />

## WAF-SEC-AUTH-002
Assign least-privilege RBAC roles for all service principals and user accounts

**Severity:** Recommended  
**Rationale:** Principle of least privilege limits blast radius of compromised credentials  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.ApiManagement/service
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.KeyVault/vaults
- Microsoft.Cache/redis
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.DBforMySQL/flexibleServers
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.CognitiveServices/accounts
- Microsoft.Search/searchServices
- Microsoft.ContainerRegistry/registries
- Microsoft.ContainerService/managedClusters

<hr />

## WAF-SEC-AUTH-003
Prefer app registrations with scoped permissions over shared API keys for client authentication

**Severity:** Recommended  
**Rationale:** App registrations support scoped permissions, token expiry, and audit logging  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.ApiManagement/service
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.KeyVault/vaults
- Microsoft.Cache/redis
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.CognitiveServices/accounts
- Microsoft.Search/searchServices

<hr />
