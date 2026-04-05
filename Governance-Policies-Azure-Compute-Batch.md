# Batch
Governance policies for Batch

**Domain:** `azure-compute`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Batch account with user-subscription pools and private networking</td><td>Batch account with AAD auth, private endpoints, VNet-injected pools, and auto-scale</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use shared key authentication for Batch</td><td>Set allowedAuthenticationModes to AAD only and use managed identity</td></tr>
<tr><td>Do not deploy pools with public IP addresses</td><td>Use VNet injection with publicIPAddressConfiguration set to NoPublicIPAddresses</td></tr>
</tbody>
</table>

### References

- [Azure Batch security best practices](https://learn.microsoft.com/azure/batch/security-best-practices)
- [Batch account with private endpoints](https://learn.microsoft.com/azure/batch/private-connectivity)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-BATCH-001">AZ-BATCH-001</a></td><td>Required</td><td>Deploy Azure Batch account with managed identity, no public access, and user-subscription pool allocation mode</td></tr>
<tr><td><a href="#AZ-BATCH-002">AZ-BATCH-002</a></td><td>Required</td><td>Deploy Batch pools with VNet injection and no public IP for compute nodes</td></tr>
<tr><td><a href="#AZ-BATCH-003">AZ-BATCH-003</a></td><td>Recommended</td><td>Configure auto-scale formulas for cost optimization</td></tr>
<tr><td><a href="#AZ-BATCH-004">AZ-BATCH-004</a></td><td>Recommended</td><td>Use container task execution for reproducible and isolated job processing</td></tr>
</tbody>
</table>

<hr />

## AZ-BATCH-001
Deploy Azure Batch account with managed identity, no public access, and user-subscription pool allocation mode

**Severity:** Required  
**Rationale:** User-subscription mode puts VMs in your subscription for VNet control; managed identity eliminates shared key usage  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Batch/batchAccounts

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-batch</td><td>Private endpoint for Batch account management plane</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.batch.azure.com</td><td>Private DNS zone for Batch account private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-batch</td><td>Diagnostic settings to route Batch service logs and task events to Log Analytics</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Batch Account Contributor</td><td>RBAC role assignment for Batch account management and pool operations</td></tr>
</tbody>
</table>

<hr />

## AZ-BATCH-002
Deploy Batch pools with VNet injection and no public IP for compute nodes

**Severity:** Required  
**Rationale:** Compute nodes with public IPs create attack surface; VNet injection enables network security group control  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Batch/batchAccounts

<hr />

## AZ-BATCH-003
Configure auto-scale formulas for cost optimization

**Severity:** Recommended  
**Rationale:** Static pools waste resources during idle periods; auto-scale adjusts capacity to workload demand  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Batch/batchAccounts

<hr />

## AZ-BATCH-004
Use container task execution for reproducible and isolated job processing

**Severity:** Recommended  
**Rationale:** Container tasks provide consistent execution environments and faster node startup via pre-fetched images  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Batch/batchAccounts

<hr />
