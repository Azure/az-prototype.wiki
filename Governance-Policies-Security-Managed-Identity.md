# Managed Identity
Governance policies for Managed Identity

**Domain:** `security`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>System-assigned identity with role</td><td>Enable system identity and assign a specific role</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not store client secrets or certificates in application config</td><td>Use managed identity; the Azure SDK handles token acquisition automatically</td></tr>
</tbody>
</table>

### References

- [Managed identities overview](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-SEC-MI-001">WAF-SEC-MI-001</a></td><td>Required</td><td>Use system-assigned managed identity for single-service resources</td></tr>
<tr><td><a href="#WAF-SEC-MI-002">WAF-SEC-MI-002</a></td><td>Required</td><td>Use user-assigned managed identity when identity is shared across resources</td></tr>
<tr><td><a href="#WAF-SEC-MI-003">WAF-SEC-MI-003</a></td><td>Required</td><td>Never use service principal client secrets for service-to-service auth</td></tr>
<tr><td><a href="#WAF-SEC-MI-004">WAF-SEC-MI-004</a></td><td>Recommended</td><td>Assign least-privilege RBAC roles, never Owner or Contributor at resource group scope</td></tr>
</tbody>
</table>

<hr />

## WAF-SEC-MI-001
Use system-assigned managed identity for single-service resources

**Severity:** Required  
**Rationale:** Lifecycle tied to the resource, no orphaned identities  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.KeyVault/vaults
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.ContainerService/managedClusters
- Microsoft.ContainerRegistry/registries
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Cache/redis
- Microsoft.CognitiveServices/accounts
- Microsoft.Search/searchServices
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.DBforMySQL/flexibleServers

<hr />

## WAF-SEC-MI-002
Use user-assigned managed identity when identity is shared across resources

**Severity:** Required  
**Rationale:** Avoids role assignment duplication and simplifies rotation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.KeyVault/vaults
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.ContainerService/managedClusters
- Microsoft.ContainerRegistry/registries
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Cache/redis
- Microsoft.CognitiveServices/accounts
- Microsoft.Search/searchServices
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.DBforMySQL/flexibleServers

<hr />

## WAF-SEC-MI-003
Never use service principal client secrets for service-to-service auth

**Severity:** Required  
**Rationale:** Secrets expire, rotate, and leak; managed identity eliminates this  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.KeyVault/vaults
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.ContainerService/managedClusters
- Microsoft.ContainerRegistry/registries
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Cache/redis
- Microsoft.CognitiveServices/accounts
- Microsoft.Search/searchServices
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.DBforMySQL/flexibleServers

<hr />

## WAF-SEC-MI-004
Assign least-privilege RBAC roles, never Owner or Contributor at resource group scope

**Severity:** Recommended  
**Rationale:** Principle of least privilege reduces blast radius  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.App/containerApps
- Microsoft.Web/sites
- Microsoft.KeyVault/vaults
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.ContainerService/managedClusters
- Microsoft.ContainerRegistry/registries
- Microsoft.ServiceBus/namespaces
- Microsoft.EventHub/namespaces
- Microsoft.Cache/redis
- Microsoft.CognitiveServices/accounts
- Microsoft.Search/searchServices
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.DBforMySQL/flexibleServers

<hr />
