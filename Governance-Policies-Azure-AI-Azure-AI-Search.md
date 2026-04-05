# Azure AI Search
Governance policies for Azure Ai Search

**Domain:** `azure-ai`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Azure AI Search with private endpoint and RBAC</td><td>Secure search service with no public access, managed identity, and private connectivity</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use API key authentication for Azure AI Search</td><td>Set disableLocalAuth=true and use RBAC with Search Index Data Reader/Contributor roles</td></tr>
<tr><td>Do not leave publicNetworkAccess enabled</td><td>Set publicNetworkAccess to disabled and use private endpoints</td></tr>
</tbody>
</table>

### References

- [Azure AI Search security overview](https://learn.microsoft.com/azure/search/search-security-overview)
- [Azure AI Search RBAC](https://learn.microsoft.com/azure/search/search-security-rbac)

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-AIS-001">AZ-AIS-001</a></td><td>Required</td><td>Deploy Azure AI Search with managed identity, disabled API key auth, and no public access</td></tr>
<tr><td><a href="#AZ-AIS-002">AZ-AIS-002</a></td><td>Recommended</td><td>Configure semantic ranking and vector search with appropriate dimensions</td></tr>
<tr><td><a href="#AZ-AIS-003">AZ-AIS-003</a></td><td>Recommended</td><td>Enable customer-managed key encryption for indexes containing sensitive data</td></tr>
</tbody>
</table>

<hr />

## AZ-AIS-001
Deploy Azure AI Search with managed identity, disabled API key auth, and no public access

**Severity:** Required  
**Rationale:** API keys cannot be scoped or audited; managed identity with RBAC provides fine-grained access control  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Search/searchServices

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-search</td><td>Private endpoint for Azure AI Search to eliminate public network exposure</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.search.windows.net</td><td>Private DNS zone for Azure AI Search private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-search</td><td>Diagnostic settings to route operational and query logs to Log Analytics</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Search Index Data Reader / Contributor</td><td>RBAC role assignment granting consuming identity the appropriate Search data-plane role</td></tr>
</tbody>
</table>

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
