# Cognitive Services
Governance policies for Cognitive Services

**Domain:** `azure-ai`

### Patterns

| Name | Description |
| ---- | ----------- |
| Cognitive Services with private endpoint and RBAC | Secure Cognitive Services deployment with no public access, managed identity, and diagnostics |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use API key authentication for Cognitive Services | Set disableLocalAuth=true and use managed identity with Cognitive Services User role |
| Do not deploy without a customSubDomainName | Always set customSubDomainName — it is required for Entra auth and private endpoints |

### References

- [Cognitive Services security baseline](https://learn.microsoft.com/azure/ai-services/security-baseline)
- [Configure virtual networks for Cognitive Services](https://learn.microsoft.com/azure/ai-services/cognitive-services-virtual-networks)

<hr />

### Checks (3)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-CS-001](#AZ-CS-001)</span> | Required | Deploy Cognitive Services with managed identity, disabled local auth, and no public access |
| <span style="text-wrap:nowrap;">[AZ-CS-002](#AZ-CS-002)</span> | Required | Set customSubDomainName on all Cognitive Services accounts |
| <span style="text-wrap:nowrap;">[AZ-CS-003](#AZ-CS-003)</span> | Recommended | Enable customer-managed key encryption for accounts processing sensitive data |

<hr />

## AZ-CS-001
Deploy Cognitive Services with managed identity, disabled local auth, and no public access

**Severity:** Required  
**Rationale:** API keys are shared secrets that cannot be scoped; managed identity provides auditable, per-service access  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.CognitiveServices/accounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-cognitive</span> | Private endpoint for Cognitive Services to eliminate public network exposure |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.cognitiveservices.azure.com</span> | Private DNS zone for Cognitive Services private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-cognitive</span> | Diagnostic settings to route audit and request logs to Log Analytics |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Cognitive Services User</span> | RBAC role assignment granting consuming identity the Cognitive Services User role |

<hr />

## AZ-CS-002
Set customSubDomainName on all Cognitive Services accounts

**Severity:** Required  
**Rationale:** Custom subdomain is required for Microsoft Entra authentication and private endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.CognitiveServices/accounts

<hr />

## AZ-CS-003
Enable customer-managed key encryption for accounts processing sensitive data

**Severity:** Recommended  
**Rationale:** CMK provides additional control over data-at-rest encryption beyond platform-managed keys  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.CognitiveServices/accounts

<hr />
