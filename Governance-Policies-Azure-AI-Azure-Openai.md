# Azure Openai
Governance policies for Azure Openai

**Domain:** `azure-ai`

### Patterns

| Name | Description |
| ---- | ----------- |
| Azure OpenAI with private endpoint and RBAC | Secure Azure OpenAI deployment with no public access, managed identity, and private connectivity |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use API key authentication for Azure OpenAI | Set disableLocalAuth=true and use managed identity with Cognitive Services OpenAI User role |
| Do not deploy models without version pinning | Always specify model.version and set versionUpgradeOption to NoAutoUpgrade |
| Do not leave publicNetworkAccess as Enabled | Set publicNetworkAccess to Disabled and use private endpoints |

### References

- [Azure OpenAI Service documentation](https://learn.microsoft.com/azure/ai-services/openai/overview)
- [Azure OpenAI networking and security](https://learn.microsoft.com/azure/ai-services/openai/how-to/managed-identity)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-AOI-001](#AZ-AOI-001)</span> | Required | Deploy Azure OpenAI with managed identity and disable API key authentication |
| <span style="text-wrap:nowrap;">[AZ-AOI-002](#AZ-AOI-002)</span> | Required | Deploy model instances with explicit capacity and version pinning |
| <span style="text-wrap:nowrap;">[AZ-AOI-003](#AZ-AOI-003)</span> | Recommended | Implement content filtering policies on all deployments |
| <span style="text-wrap:nowrap;">[AZ-AOI-004](#AZ-AOI-004)</span> | Recommended | Configure rate limiting and retry logic in consuming applications |

<hr />

## AZ-AOI-001
Deploy Azure OpenAI with managed identity and disable API key authentication

**Severity:** Required  
**Rationale:** API keys are long-lived credentials that cannot be scoped; managed identity eliminates credential management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.CognitiveServices/accounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-openai</span> | Private endpoint for Azure OpenAI to eliminate public network exposure |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.openai.azure.com</span> | Private DNS zone for Azure OpenAI private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-openai</span> | Diagnostic settings to route audit and request logs to Log Analytics |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Cognitive Services OpenAI User</span> | RBAC role assignment granting consuming identity the Cognitive Services OpenAI User role |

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
