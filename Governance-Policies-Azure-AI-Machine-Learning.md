# Machine Learning
Governance policies for Machine Learning

**Domain:** `azure-ai`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>ML workspace with managed network and CMK</td><td>Secure ML workspace with network isolation, CMK encryption, and associated resources</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy ML workspace without associated Key Vault, Storage, and App Insights</td><td>Always provision the four required dependency resources before workspace creation</td></tr>
<tr><td>Do not use workspace access keys for programmatic access</td><td>Use managed identity and RBAC role assignments (AzureML Data Scientist)</td></tr>
<tr><td>Do not deploy compute with public IPs</td><td>Set enableNodePublicIp=false and use managed network isolation</td></tr>
</tbody>
</table>

### References

- [Azure Machine Learning security baseline](https://learn.microsoft.com/azure/machine-learning/security-baseline)
- [Configure managed network isolation](https://learn.microsoft.com/azure/machine-learning/how-to-managed-network)

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-ML-001">AZ-ML-001</a></td><td>Required</td><td>Deploy Azure Machine Learning workspace with managed identity, high business impact, and no public access</td></tr>
<tr><td><a href="#AZ-ML-002">AZ-ML-002</a></td><td>Required</td><td>Deploy compute instances and clusters with managed identity and no public IP</td></tr>
<tr><td><a href="#AZ-ML-003">AZ-ML-003</a></td><td>Recommended</td><td>Use managed online endpoints with managed identity for model serving</td></tr>
</tbody>
</table>

<hr />

## AZ-ML-001
Deploy Azure Machine Learning workspace with managed identity, high business impact, and no public access

**Severity:** Required  
**Rationale:** ML workspaces handle sensitive training data and models; managed identity eliminates credential sprawl  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.MachineLearningServices/workspaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-ml-workspace</td><td>Private endpoint for ML workspace to eliminate public network exposure</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.api.azureml.ms</td><td>Private DNS zone for ML workspace API endpoint</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.notebooks.azure.net</td><td>Private DNS zone for ML workspace notebook endpoint</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-ml-workspace</td><td>Diagnostic settings to route ML workspace activity logs to Log Analytics</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>AzureML Data Scientist / Compute Operator</td><td>RBAC role assignments for data scientists and compute operators</td></tr>
</tbody>
</table>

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
