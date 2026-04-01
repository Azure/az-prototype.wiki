# Azure AI Services Policies

**5 services, 16 rules**

---

## Azure Ai Search

**File**: `azure-ai-search.policy.yaml`
**Services**: azure-ai-search

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-AIS-001 | **[required]** Deploy Azure AI Search with managed identity, disabled API key auth, and no public access<br /><br />NEVER: Never hardcode search admin keys or query keys in source code or IaC<br />NEVER: Never set disableLocalAuth to false — always use Microsoft Entra authentication<br />NEVER: Never set publicNetworkAccess to enabled without compensating network controls<br />NEVER: Never use admin keys for query operations — use query keys or RBAC | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-AIS-002 | **[recommended]** Configure semantic ranking and vector search with appropriate dimensions | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-AIS-003 | **[recommended]** Enable customer-managed key encryption for indexes containing sensitive data | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |

### Anti-Patterns

- **Don't**: Do not use API key authentication for Azure AI Search
  **Instead**: Set disableLocalAuth=true and use RBAC with Search Index Data Reader/Contributor roles
- **Don't**: Do not leave publicNetworkAccess enabled
  **Instead**: Set publicNetworkAccess to disabled and use private endpoints

<details><summary>References</summary>

- [Azure AI Search security overview](https://learn.microsoft.com/azure/search/search-security-overview)
- [Azure AI Search RBAC](https://learn.microsoft.com/azure/search/search-security-rbac)

</details>

---

## Azure Openai

**File**: `azure-openai.policy.yaml`
**Services**: azure-openai

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-AOI-001 | **[required]** Deploy Azure OpenAI with managed identity and disable API key authentication<br /><br />NEVER: Never hardcode API keys in source code or IaC templates<br />NEVER: Never set disableLocalAuth to false — always disable key-based authentication<br />NEVER: Never set publicNetworkAccess to Enabled without compensating network controls<br />NEVER: Never embed endpoint URLs with keys in application configuration<br />NEVER: Never use Cognitive Services Contributor role when Cognitive Services OpenAI User suffices | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-AOI-002 | **[required]** Deploy model instances with explicit capacity and version pinning<br /><br />NEVER: Never omit model version — always pin to a specific version string<br />NEVER: Never use versionUpgradeOption 'OnceNewDefaultVersionAvailable' in production<br />NEVER: Never deploy without explicit capacity (sku.capacity) | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-AOI-003 | **[recommended]** Implement content filtering policies on all deployments | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-AOI-004 | **[recommended]** Configure rate limiting and retry logic in consuming applications | `app-developer`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not use API key authentication for Azure OpenAI
  **Instead**: Set disableLocalAuth=true and use managed identity with Cognitive Services OpenAI User role
- **Don't**: Do not deploy models without version pinning
  **Instead**: Always specify model.version and set versionUpgradeOption to NoAutoUpgrade
- **Don't**: Do not leave publicNetworkAccess as Enabled
  **Instead**: Set publicNetworkAccess to Disabled and use private endpoints

<details><summary>References</summary>

- [Azure OpenAI Service documentation](https://learn.microsoft.com/azure/ai-services/openai/overview)
- [Azure OpenAI networking and security](https://learn.microsoft.com/azure/ai-services/openai/how-to/managed-identity)

</details>

---

## Bot Service

**File**: `bot-service.policy.yaml`
**Services**: bot-service

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-BOT-001 | **[required]** Deploy Azure Bot Service with managed identity and isolated network configuration<br /><br />NEVER: Never hardcode MSA app passwords or client secrets in IaC<br />NEVER: Never use msaAppType 'SingleTenant' with hardcoded credentials — use UserAssignedMSI<br />NEVER: Never set disableLocalAuth to false<br />NEVER: Never enable V1 Direct Line protocol — it lacks enhanced authentication<br />NEVER: Never leave trustedOrigins empty on Direct Line channels with isSecureSiteEnabled | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-BOT-002 | **[required]** Configure Direct Line channels with enhanced authentication and trusted origins | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-BOT-003 | **[recommended]** Enable Application Insights for bot telemetry and conversation analytics | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use MSA app passwords for bot authentication
  **Instead**: Use msaAppType=UserAssignedMSI with a user-assigned managed identity
- **Don't**: Do not enable Direct Line V1 protocol
  **Instead**: Use V3 with isSecureSiteEnabled=true and configure trustedOrigins

<details><summary>References</summary>

- [Azure Bot Service security best practices](https://learn.microsoft.com/azure/bot-service/bot-builder-security-guidelines)
- [Bot Direct Line enhanced authentication](https://learn.microsoft.com/azure/bot-service/rest-api/bot-framework-rest-direct-line-3-0-authentication)

</details>

---

## Cognitive Services

**File**: `cognitive-services.policy.yaml`
**Services**: cognitive-services

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-CS-001 | **[required]** Deploy Cognitive Services with managed identity, disabled local auth, and no public access<br /><br />NEVER: Never hardcode API keys in source code or IaC templates<br />NEVER: Never set disableLocalAuth to false — always disable key-based authentication<br />NEVER: Never set publicNetworkAccess to Enabled without compensating network controls<br />NEVER: Never use Cognitive Services Contributor when Cognitive Services User suffices<br />NEVER: Never omit customSubDomainName — it is required for Microsoft Entra authentication | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-CS-002 | **[required]** Set customSubDomainName on all Cognitive Services accounts | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-CS-003 | **[recommended]** Enable customer-managed key encryption for accounts processing sensitive data | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |

### Anti-Patterns

- **Don't**: Do not use API key authentication for Cognitive Services
  **Instead**: Set disableLocalAuth=true and use managed identity with Cognitive Services User role
- **Don't**: Do not deploy without a customSubDomainName
  **Instead**: Always set customSubDomainName — it is required for Entra auth and private endpoints

<details><summary>References</summary>

- [Cognitive Services security baseline](https://learn.microsoft.com/azure/ai-services/security-baseline)
- [Configure virtual networks for Cognitive Services](https://learn.microsoft.com/azure/ai-services/cognitive-services-virtual-networks)

</details>

---

## Machine Learning

**File**: `machine-learning.policy.yaml`
**Services**: machine-learning

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-ML-001 | **[required]** Deploy Azure Machine Learning workspace with managed identity, high business impact, and no public access<br /><br />NEVER: Never hardcode storage account keys or workspace secrets in IaC<br />NEVER: Never set publicNetworkAccess to Enabled without managed network isolation<br />NEVER: Never disable hbiWorkspace when processing sensitive/regulated data<br />NEVER: Never use v1LegacyMode — always use v2 APIs<br />NEVER: Never create compute instances without managed identity<br />NEVER: Never skip associated Key Vault, Storage Account, or Application Insights dependencies | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ML-002 | **[required]** Deploy compute instances and clusters with managed identity and no public IP<br /><br />NEVER: Never set enableNodePublicIp to true<br />NEVER: Never create compute without managed identity<br />NEVER: Never skip idle shutdown configuration — set idleTimeBeforeShutdown to avoid cost waste | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ML-003 | **[recommended]** Use managed online endpoints with managed identity for model serving | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |

### Anti-Patterns

- **Don't**: Do not deploy ML workspace without associated Key Vault, Storage, and App Insights
  **Instead**: Always provision the four required dependency resources before workspace creation
- **Don't**: Do not use workspace access keys for programmatic access
  **Instead**: Use managed identity and RBAC role assignments (AzureML Data Scientist)
- **Don't**: Do not deploy compute with public IPs
  **Instead**: Set enableNodePublicIp=false and use managed network isolation

<details><summary>References</summary>

- [Azure Machine Learning security baseline](https://learn.microsoft.com/azure/machine-learning/security-baseline)
- [Configure managed network isolation](https://learn.microsoft.com/azure/machine-learning/how-to-managed-network)

</details>

---
