# Cognitive Services
Governance policies for Cognitive Services

**Domain:** `azure-ai`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Cognitive Services with private endpoint and RBAC</td><td>Secure Cognitive Services deployment with no public access, managed identity, and diagnostics</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use API key authentication for Cognitive Services</td><td>Set disableLocalAuth=true and use managed identity with Cognitive Services User role</td></tr>
<tr><td>Do not deploy without a customSubDomainName</td><td>Always set customSubDomainName — it is required for Entra auth and private endpoints</td></tr>
</tbody>
</table>

### References

- [Cognitive Services security baseline](https://learn.microsoft.com/azure/ai-services/security-baseline)
- [Configure virtual networks for Cognitive Services](https://learn.microsoft.com/azure/ai-services/cognitive-services-virtual-networks)

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-CS-001">AZ-CS-001</a></td><td>Required</td><td>Deploy Cognitive Services with managed identity, disabled local auth, and no public access</td></tr>
<tr><td><a href="#AZ-CS-002">AZ-CS-002</a></td><td>Required</td><td>Set customSubDomainName on all Cognitive Services accounts</td></tr>
<tr><td><a href="#AZ-CS-003">AZ-CS-003</a></td><td>Recommended</td><td>Enable customer-managed key encryption for accounts processing sensitive data</td></tr>
</tbody>
</table>

<hr />

## AZ-CS-001
Deploy Cognitive Services with managed identity, disabled local auth, and no public access

**Severity:** Required  
**Rationale:** API keys are shared secrets that cannot be scoped; managed identity provides auditable, per-service access  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.CognitiveServices/accounts

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-cognitive</td><td>Private endpoint for Cognitive Services to eliminate public network exposure</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.cognitiveservices.azure.com</td><td>Private DNS zone for Cognitive Services private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-cognitive</td><td>Diagnostic settings to route audit and request logs to Log Analytics</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Cognitive Services User</td><td>RBAC role assignment granting consuming identity the Cognitive Services User role</td></tr>
</tbody>
</table>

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
