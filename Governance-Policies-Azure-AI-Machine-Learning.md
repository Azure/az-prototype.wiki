# Machine Learning
Governance policies for Machine Learning

**Domain:** `azure-ai`

### Patterns

| Name | Description |
| ---- | ----------- |
| ML workspace with managed network and CMK | Secure ML workspace with network isolation, CMK encryption, and associated resources |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy ML workspace without associated Key Vault, Storage, and App Insights | Always provision the four required dependency resources before workspace creation |
| Do not use workspace access keys for programmatic access | Use managed identity and RBAC role assignments (AzureML Data Scientist) |
| Do not deploy compute with public IPs | Set enableNodePublicIp=false and use managed network isolation |

### References

- [Azure Machine Learning security baseline](https://learn.microsoft.com/azure/machine-learning/security-baseline)
- [Configure managed network isolation](https://learn.microsoft.com/azure/machine-learning/how-to-managed-network)

<hr />

### Checks (3)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-ML-001](#AZ-ML-001)</span> | Required | Deploy Azure Machine Learning workspace with managed identity, high business impact, and no public access |
| <span style="text-wrap:nowrap;">[AZ-ML-002](#AZ-ML-002)</span> | Required | Deploy compute instances and clusters with managed identity and no public IP |
| <span style="text-wrap:nowrap;">[AZ-ML-003](#AZ-ML-003)</span> | Recommended | Use managed online endpoints with managed identity for model serving |

<hr />

## AZ-ML-001
Deploy Azure Machine Learning workspace with managed identity, high business impact, and no public access

**Severity:** Required  
**Rationale:** ML workspaces handle sensitive training data and models; managed identity eliminates credential sprawl  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.MachineLearningServices/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-ml-workspace</span> | Private endpoint for ML workspace to eliminate public network exposure |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.api.azureml.ms</span> | Private DNS zone for ML workspace API endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.notebooks.azure.net</span> | Private DNS zone for ML workspace notebook endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-ml-workspace</span> | Diagnostic settings to route ML workspace activity logs to Log Analytics |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">AzureML Data Scientist / Compute Operator</span> | RBAC role assignments for data scientists and compute operators |

<hr />

## AZ-ML-002
Deploy compute instances and clusters with managed identity and no public IP

**Severity:** Required  
**Rationale:** Compute resources with public IPs and no identity create attack surface and credential risk  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.MachineLearningServices/workspaces

<hr />

## AZ-ML-003
Use managed online endpoints with managed identity for model serving

**Severity:** Recommended  
**Rationale:** Managed endpoints handle scaling, versioning, and traffic splitting; managed identity secures model access  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.MachineLearningServices/workspaces

<hr />
