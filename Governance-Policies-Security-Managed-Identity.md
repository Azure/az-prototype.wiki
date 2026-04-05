# Managed Identity
Governance policies for Managed Identity

**Domain:** `security`

### Patterns

| Name | Description |
| ---- | ----------- |
| System-assigned identity with role | Enable system identity and assign a specific role |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not store client secrets or certificates in application config | Use managed identity; the Azure SDK handles token acquisition automatically |

### References

- [Managed identities overview](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[WAF-SEC-MI-001](#WAF-SEC-MI-001)</span> | Required | Use system-assigned managed identity for single-service resources |
| <span style="text-wrap:nowrap;">[WAF-SEC-MI-002](#WAF-SEC-MI-002)</span> | Required | Use user-assigned managed identity when identity is shared across resources |
| <span style="text-wrap:nowrap;">[WAF-SEC-MI-003](#WAF-SEC-MI-003)</span> | Required | Never use service principal client secrets for service-to-service auth |
| <span style="text-wrap:nowrap;">[WAF-SEC-MI-004](#WAF-SEC-MI-004)</span> | Recommended | Assign least-privilege RBAC roles, never Owner or Contributor at resource group scope |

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
