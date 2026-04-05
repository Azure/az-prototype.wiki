# Azure Openai
Governance policies for Azure Openai

**Domain:** `azure-ai`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Azure OpenAI with private endpoint and RBAC</td><td>Secure Azure OpenAI deployment with no public access, managed identity, and private connectivity</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use API key authentication for Azure OpenAI</td><td>Set disableLocalAuth=true and use managed identity with Cognitive Services OpenAI User role</td></tr>
<tr><td>Do not deploy models without version pinning</td><td>Always specify model.version and set versionUpgradeOption to NoAutoUpgrade</td></tr>
<tr><td>Do not leave publicNetworkAccess as Enabled</td><td>Set publicNetworkAccess to Disabled and use private endpoints</td></tr>
</tbody>
</table>

### References

- [Azure OpenAI Service documentation](https://learn.microsoft.com/azure/ai-services/openai/overview)
- [Azure OpenAI networking and security](https://learn.microsoft.com/azure/ai-services/openai/how-to/managed-identity)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-AOI-001">AZ-AOI-001</a></td><td>Required</td><td>Deploy Azure OpenAI with managed identity and disable API key authentication</td></tr>
<tr><td><a href="#AZ-AOI-002">AZ-AOI-002</a></td><td>Required</td><td>Deploy model instances with explicit capacity and version pinning</td></tr>
<tr><td><a href="#AZ-AOI-003">AZ-AOI-003</a></td><td>Recommended</td><td>Implement content filtering policies on all deployments</td></tr>
<tr><td><a href="#AZ-AOI-004">AZ-AOI-004</a></td><td>Recommended</td><td>Configure rate limiting and retry logic in consuming applications</td></tr>
</tbody>
</table>

<hr />

## AZ-AOI-001
Deploy Azure OpenAI with managed identity and disable API key authentication

**Severity:** Required  
**Rationale:** API keys are long-lived credentials that cannot be scoped; managed identity eliminates credential management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.CognitiveServices/accounts

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-openai</td><td>Private endpoint for Azure OpenAI to eliminate public network exposure</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.openai.azure.com</td><td>Private DNS zone for Azure OpenAI private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-openai</td><td>Diagnostic settings to route audit and request logs to Log Analytics</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Cognitive Services OpenAI User</td><td>RBAC role assignment granting consuming identity the Cognitive Services OpenAI User role</td></tr>
</tbody>
</table>

<hr />

## AZ-AOI-002
Deploy model instances with explicit capacity and version pinning

**Severity:** Required  
**Rationale:** Unpinned model versions cause non-deterministic behavior; unset capacity causes throttling  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.CognitiveServices/accounts

<hr />

## AZ-AOI-003
Implement content filtering policies on all deployments

**Severity:** Recommended  
**Rationale:** Content filtering prevents misuse and ensures responsible AI compliance  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.CognitiveServices/accounts

<hr />

## AZ-AOI-004
Configure rate limiting and retry logic in consuming applications

**Severity:** Recommended  
**Rationale:** Azure OpenAI enforces TPM and RPM limits; clients must handle 429 responses gracefully  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect`

### Targets

- Microsoft.CognitiveServices/accounts

<hr />
