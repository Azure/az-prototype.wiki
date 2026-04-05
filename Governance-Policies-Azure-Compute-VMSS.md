# VMSS
Governance policies for Vmss

**Domain:** `azure-compute`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>VMSS Flexible with autoscale and encryption</td><td>Zone-redundant VMSS with Flexible orchestration, CMK encryption, and autoscale</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use Uniform orchestration for new VMSS deployments</td><td>Use Flexible orchestration mode for better availability and flexibility</td></tr>
<tr><td>Do not use password authentication for Linux VMSS instances</td><td>Use SSH key authentication with disablePasswordAuthentication: true</td></tr>
</tbody>
</table>

### References

- [VMSS documentation](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview)
- [Flexible orchestration mode](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-VMSS-001">AZ-VMSS-001</a></td><td>Required</td><td>Deploy VMSS with Flexible orchestration mode, managed identity, and zone distribution</td></tr>
<tr><td><a href="#AZ-VMSS-002">AZ-VMSS-002</a></td><td>Required</td><td>Enable encryption at host for VMSS instances</td></tr>
<tr><td><a href="#AZ-VMSS-003">AZ-VMSS-003</a></td><td>Required</td><td>Configure autoscale rules based on relevant metrics</td></tr>
<tr><td><a href="#AZ-VMSS-004">AZ-VMSS-004</a></td><td>Recommended</td><td>Enable automatic OS upgrades and automatic instance repairs</td></tr>
</tbody>
</table>

<hr />

## AZ-VMSS-001
Deploy VMSS with Flexible orchestration mode, managed identity, and zone distribution

**Severity:** Required  
**Rationale:** Flexible mode is the recommended orchestration; Uniform is legacy. Managed identity eliminates credential management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/networkSecurityGroups</td><td>nsg-vmss</td><td>Network security group applied to VMSS network interface configurations</td></tr>
<tr><td>Microsoft.Network/loadBalancers</td><td>lb-vmss</td><td>Standard load balancer for distributing traffic across VMSS instances</td></tr>
<tr><td>Microsoft.Compute/diskEncryptionSets</td><td>des-cmk</td><td>Disk Encryption Set with customer-managed key for VMSS OS and data disks</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-vmss</td><td>Diagnostic settings for VMSS instance metrics and boot diagnostics</td></tr>
<tr><td>Microsoft.Insights/autoscaleSettings</td><td>autoscale-vmss</td><td>Autoscale rules for CPU-based scale-out and scale-in of VMSS instances</td></tr>
</tbody>
</table>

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

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Compute/virtualMachineScaleSets</td><td>vmss-target</td><td>Target VMSS that autoscale settings apply to</td></tr>
</tbody>
</table>

<hr />

## AZ-VMSS-004
Enable automatic OS upgrades and automatic instance repairs

**Severity:** Recommended  
**Rationale:** Automatic upgrades keep instances patched; automatic repairs replace unhealthy instances  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/loadBalancers/probes</td><td>health-probe</td><td>Load balancer health probe providing health signal for automatic instance repairs</td></tr>
</tbody>
</table>

<hr />
