# VMSS
Governance policies for Vmss

**Domain:** `azure-compute`

### Patterns

| Name | Description |
| ---- | ----------- |
| VMSS Flexible with autoscale and encryption | Zone-redundant VMSS with Flexible orchestration, CMK encryption, and autoscale |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use Uniform orchestration for new VMSS deployments | Use Flexible orchestration mode for better availability and flexibility |
| Do not use password authentication for Linux VMSS instances | Use SSH key authentication with disablePasswordAuthentication: true |

### References

- [VMSS documentation](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview)
- [Flexible orchestration mode](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-VMSS-001](#AZ-VMSS-001)</span> | Required | Deploy VMSS with Flexible orchestration mode, managed identity, and zone distribution |
| <span style="text-wrap:nowrap;">[AZ-VMSS-002](#AZ-VMSS-002)</span> | Required | Enable encryption at host for VMSS instances |
| <span style="text-wrap:nowrap;">[AZ-VMSS-003](#AZ-VMSS-003)</span> | Required | Configure autoscale rules based on relevant metrics |
| <span style="text-wrap:nowrap;">[AZ-VMSS-004](#AZ-VMSS-004)</span> | Recommended | Enable automatic OS upgrades and automatic instance repairs |

<hr />

## AZ-VMSS-001
Deploy VMSS with Flexible orchestration mode, managed identity, and zone distribution

**Severity:** Required  
**Rationale:** Flexible mode is the recommended orchestration; Uniform is legacy. Managed identity eliminates credential management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/networkSecurityGroups</span> | <span style="text-wrap:nowrap;">nsg-vmss</span> | Network security group applied to VMSS network interface configurations |
| <span style="text-wrap:nowrap;">Microsoft.Network/loadBalancers</span> | <span style="text-wrap:nowrap;">lb-vmss</span> | Standard load balancer for distributing traffic across VMSS instances |
| <span style="text-wrap:nowrap;">Microsoft.Compute/diskEncryptionSets</span> | <span style="text-wrap:nowrap;">des-cmk</span> | Disk Encryption Set with customer-managed key for VMSS OS and data disks |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-vmss</span> | Diagnostic settings for VMSS instance metrics and boot diagnostics |
| <span style="text-wrap:nowrap;">Microsoft.Insights/autoscaleSettings</span> | <span style="text-wrap:nowrap;">autoscale-vmss</span> | Autoscale rules for CPU-based scale-out and scale-in of VMSS instances |

<hr />

## AZ-VMSS-002
Enable encryption at host for VMSS instances

**Severity:** Required  
**Rationale:** Encryption at host ensures temp disks, caches, and data-in-transit to storage are encrypted  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

<hr />

## AZ-VMSS-003
Configure autoscale rules based on relevant metrics

**Severity:** Required  
**Rationale:** Without autoscale, VMSS requires manual capacity management and cannot respond to load changes  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Compute/virtualMachineScaleSets</span> | <span style="text-wrap:nowrap;">vmss-target</span> | Target VMSS that autoscale settings apply to |

<hr />

## AZ-VMSS-004
Enable automatic OS upgrades and automatic instance repairs

**Severity:** Recommended  
**Rationale:** Automatic upgrades keep instances patched; automatic repairs replace unhealthy instances  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/loadBalancers/probes</span> | <span style="text-wrap:nowrap;">health-probe</span> | Load balancer health probe providing health signal for automatic instance repairs |

<hr />
