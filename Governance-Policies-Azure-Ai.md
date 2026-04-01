# Azure AI Services Policies

**5 services, 16 rules**

---

## Azure Ai Search

**File**: `azure-ai-search.policy.yaml`
**Services**: azure-ai-search

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| AIS-001 | required | Deploy Azure AI Search with managed identity, disabled API key auth, and no public access |
| AIS-002 | recommended | Configure semantic ranking and vector search with appropriate dimensions |
| AIS-003 | recommended | Enable customer-managed key encryption for indexes containing sensitive data |

**AIS-001 Prohibitions:**
- Never hardcode search admin keys or query keys in source code or IaC
- Never set disableLocalAuth to false — always use Microsoft Entra authentication
- Never set publicNetworkAccess to enabled without compensating network controls
- Never use admin keys for query operations — use query keys or RBAC

### Anti-Patterns

- **Don't**: Do not use API key authentication for Azure AI Search
  **Instead**: Set disableLocalAuth=true and use RBAC with Search Index Data Reader/Contributor roles
- **Don't**: Do not leave publicNetworkAccess enabled
  **Instead**: Set publicNetworkAccess to disabled and use private endpoints

### References

- [Azure AI Search security overview](https://learn.microsoft.com/azure/search/search-security-overview)
- [Azure AI Search RBAC](https://learn.microsoft.com/azure/search/search-security-rbac)

---

## Azure Openai

**File**: `azure-openai.policy.yaml`
**Services**: azure-openai

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| AOI-001 | required | Deploy Azure OpenAI with managed identity and disable API key authentication |
| AOI-002 | required | Deploy model instances with explicit capacity and version pinning |
| AOI-003 | recommended | Implement content filtering policies on all deployments |
| AOI-004 | recommended | Configure rate limiting and retry logic in consuming applications |

**AOI-001 Prohibitions:**
- Never hardcode API keys in source code or IaC templates
- Never set disableLocalAuth to false — always disable key-based authentication
- Never set publicNetworkAccess to Enabled without compensating network controls
- Never embed endpoint URLs with keys in application configuration
- Never use Cognitive Services Contributor role when Cognitive Services OpenAI User suffices

**AOI-002 Prohibitions:**
- Never omit model version — always pin to a specific version string
- Never use versionUpgradeOption 'OnceNewDefaultVersionAvailable' in production
- Never deploy without explicit capacity (sku.capacity)

### Anti-Patterns

- **Don't**: Do not use API key authentication for Azure OpenAI
  **Instead**: Set disableLocalAuth=true and use managed identity with Cognitive Services OpenAI User role
- **Don't**: Do not deploy models without version pinning
  **Instead**: Always specify model.version and set versionUpgradeOption to NoAutoUpgrade
- **Don't**: Do not leave publicNetworkAccess as Enabled
  **Instead**: Set publicNetworkAccess to Disabled and use private endpoints

### References

- [Azure OpenAI Service documentation](https://learn.microsoft.com/azure/ai-services/openai/overview)
- [Azure OpenAI networking and security](https://learn.microsoft.com/azure/ai-services/openai/how-to/managed-identity)

---

## Bot Service

**File**: `bot-service.policy.yaml`
**Services**: bot-service

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| BOT-001 | required | Deploy Azure Bot Service with managed identity and isolated network configuration |
| BOT-002 | required | Configure Direct Line channels with enhanced authentication and trusted origins |
| BOT-003 | recommended | Enable Application Insights for bot telemetry and conversation analytics |

**BOT-001 Prohibitions:**
- Never hardcode MSA app passwords or client secrets in IaC
- Never use msaAppType 'SingleTenant' with hardcoded credentials — use UserAssignedMSI
- Never set disableLocalAuth to false
- Never enable V1 Direct Line protocol — it lacks enhanced authentication
- Never leave trustedOrigins empty on Direct Line channels with isSecureSiteEnabled

### Anti-Patterns

- **Don't**: Do not use MSA app passwords for bot authentication
  **Instead**: Use msaAppType=UserAssignedMSI with a user-assigned managed identity
- **Don't**: Do not enable Direct Line V1 protocol
  **Instead**: Use V3 with isSecureSiteEnabled=true and configure trustedOrigins

### References

- [Azure Bot Service security best practices](https://learn.microsoft.com/azure/bot-service/bot-builder-security-guidelines)
- [Bot Direct Line enhanced authentication](https://learn.microsoft.com/azure/bot-service/rest-api/bot-framework-rest-direct-line-3-0-authentication)

---

## Cognitive Services

**File**: `cognitive-services.policy.yaml`
**Services**: cognitive-services

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| CS-001 | required | Deploy Cognitive Services with managed identity, disabled local auth, and no public access |
| CS-002 | required | Set customSubDomainName on all Cognitive Services accounts |
| CS-003 | recommended | Enable customer-managed key encryption for accounts processing sensitive data |

**CS-001 Prohibitions:**
- Never hardcode API keys in source code or IaC templates
- Never set disableLocalAuth to false — always disable key-based authentication
- Never set publicNetworkAccess to Enabled without compensating network controls
- Never use Cognitive Services Contributor when Cognitive Services User suffices
- Never omit customSubDomainName — it is required for Microsoft Entra authentication

### Anti-Patterns

- **Don't**: Do not use API key authentication for Cognitive Services
  **Instead**: Set disableLocalAuth=true and use managed identity with Cognitive Services User role
- **Don't**: Do not deploy without a customSubDomainName
  **Instead**: Always set customSubDomainName — it is required for Entra auth and private endpoints

### References

- [Cognitive Services security baseline](https://learn.microsoft.com/azure/ai-services/security-baseline)
- [Configure virtual networks for Cognitive Services](https://learn.microsoft.com/azure/ai-services/cognitive-services-virtual-networks)

---

## Machine Learning

**File**: `machine-learning.policy.yaml`
**Services**: machine-learning

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| ML-001 | required | Deploy Azure Machine Learning workspace with managed identity, high business impact, and no public access |
| ML-002 | required | Deploy compute instances and clusters with managed identity and no public IP |
| ML-003 | recommended | Use managed online endpoints with managed identity for model serving |

**ML-001 Prohibitions:**
- Never hardcode storage account keys or workspace secrets in IaC
- Never set publicNetworkAccess to Enabled without managed network isolation
- Never disable hbiWorkspace when processing sensitive/regulated data
- Never use v1LegacyMode — always use v2 APIs
- Never create compute instances without managed identity
- Never skip associated Key Vault, Storage Account, or Application Insights dependencies

**ML-002 Prohibitions:**
- Never set enableNodePublicIp to true
- Never create compute without managed identity
- Never skip idle shutdown configuration — set idleTimeBeforeShutdown to avoid cost waste

### Anti-Patterns

- **Don't**: Do not deploy ML workspace without associated Key Vault, Storage, and App Insights
  **Instead**: Always provision the four required dependency resources before workspace creation
- **Don't**: Do not use workspace access keys for programmatic access
  **Instead**: Use managed identity and RBAC role assignments (AzureML Data Scientist)
- **Don't**: Do not deploy compute with public IPs
  **Instead**: Set enableNodePublicIp=false and use managed network isolation

### References

- [Azure Machine Learning security baseline](https://learn.microsoft.com/azure/machine-learning/security-baseline)
- [Configure managed network isolation](https://learn.microsoft.com/azure/machine-learning/how-to-managed-network)

---
