# Batch
Governance policies for Batch

**Domain:** `azure-compute`

### Patterns

| Name | Description |
| ---- | ----------- |
| Batch account with user-subscription pools and private networking | Batch account with AAD auth, private endpoints, VNet-injected pools, and auto-scale |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use shared key authentication for Batch | Set allowedAuthenticationModes to AAD only and use managed identity |
| Do not deploy pools with public IP addresses | Use VNet injection with publicIPAddressConfiguration set to NoPublicIPAddresses |

### References

- [Azure Batch security best practices](https://learn.microsoft.com/azure/batch/security-best-practices)
- [Batch account with private endpoints](https://learn.microsoft.com/azure/batch/private-connectivity)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-BATCH-001](#AZ-BATCH-001)</span> | Required | Deploy Azure Batch account with managed identity, no public access, and user-subscription pool allocation mode |
| <span style="text-wrap:nowrap;">[AZ-BATCH-002](#AZ-BATCH-002)</span> | Required | Deploy Batch pools with VNet injection and no public IP for compute nodes |
| <span style="text-wrap:nowrap;">[AZ-BATCH-003](#AZ-BATCH-003)</span> | Recommended | Configure auto-scale formulas for cost optimization |
| <span style="text-wrap:nowrap;">[AZ-BATCH-004](#AZ-BATCH-004)</span> | Recommended | Use container task execution for reproducible and isolated job processing |

<hr />

## AZ-BATCH-001
Deploy Azure Batch account with managed identity, no public access, and user-subscription pool allocation mode

**Severity:** Required  
**Rationale:** User-subscription mode puts VMs in your subscription for VNet control; managed identity eliminates shared key usage  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Batch/batchAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-batch</span> | Private endpoint for Batch account management plane |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.batch.azure.com</span> | Private DNS zone for Batch account private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-batch</span> | Diagnostic settings to route Batch service logs and task events to Log Analytics |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Batch Account Contributor</span> | RBAC role assignment for Batch account management and pool operations |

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
