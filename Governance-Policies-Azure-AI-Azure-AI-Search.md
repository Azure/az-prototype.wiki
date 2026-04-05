# Azure AI Search
Governance policies for Azure Ai Search

**Domain:** `azure-ai`

### Patterns

| Name | Description |
| ---- | ----------- |
| Azure AI Search with private endpoint and RBAC | Secure search service with no public access, managed identity, and private connectivity |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use API key authentication for Azure AI Search | Set disableLocalAuth=true and use RBAC with Search Index Data Reader/Contributor roles |
| Do not leave publicNetworkAccess enabled | Set publicNetworkAccess to disabled and use private endpoints |

### References

- [Azure AI Search security overview](https://learn.microsoft.com/azure/search/search-security-overview)
- [Azure AI Search RBAC](https://learn.microsoft.com/azure/search/search-security-rbac)

<hr />

### Checks (3)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-AIS-001](#AZ-AIS-001)</span> | Required | Deploy Azure AI Search with managed identity, disabled API key auth, and no public access |
| <span style="text-wrap:nowrap;">[AZ-AIS-002](#AZ-AIS-002)</span> | Recommended | Configure semantic ranking and vector search with appropriate dimensions |
| <span style="text-wrap:nowrap;">[AZ-AIS-003](#AZ-AIS-003)</span> | Recommended | Enable customer-managed key encryption for indexes containing sensitive data |

<hr />

## AZ-AIS-001
Deploy Azure AI Search with managed identity, disabled API key auth, and no public access

**Severity:** Required  
**Rationale:** API keys cannot be scoped or audited; managed identity with RBAC provides fine-grained access control  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Search/searchServices

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-search</span> | Private endpoint for Azure AI Search to eliminate public network exposure |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.search.windows.net</span> | Private DNS zone for Azure AI Search private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-search</span> | Diagnostic settings to route operational and query logs to Log Analytics |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Search Index Data Reader / Contributor</span> | RBAC role assignment granting consuming identity the appropriate Search data-plane role |

<hr />

## AZ-AIS-002
Configure semantic ranking and vector search with appropriate dimensions

**Severity:** Recommended  
**Rationale:** Semantic ranker improves relevance; vector dimensions must match the embedding model  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Search/searchServices

<hr />

## AZ-AIS-003
Enable customer-managed key encryption for indexes containing sensitive data

**Severity:** Recommended  
**Rationale:** CMK encryption provides an additional layer of control over data-at-rest encryption  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Search/searchServices

<hr />
