# Virtual Machines
Governance policies for Virtual Machines

**Domain:** `azure-compute`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Production VM with full security baseline</td><td>Linux VM with Trusted Launch, CMK encryption, managed identity, and monitoring</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use password authentication for Linux VMs</td><td>Use SSH key authentication with disablePasswordAuthentication: true</td></tr>
<tr><td>Do not assign public IPs directly to VMs</td><td>Use Azure Bastion for management and internal load balancers for application access</td></tr>
<tr><td>Do not deploy VMs without encryption at host</td><td>Enable encryptionAtHost: true in the security profile</td></tr>
</tbody>
</table>

### References

- [Virtual machines documentation](https://learn.microsoft.com/azure/virtual-machines/overview)
- [Trusted Launch for VMs](https://learn.microsoft.com/azure/virtual-machines/trusted-launch)
- [Azure Monitor Agent](https://learn.microsoft.com/azure/azure-monitor/agents/azure-monitor-agent-overview)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-VM-001">AZ-VM-001</a></td><td>Required</td><td>Deploy VMs with managed identity, SSH key auth (Linux), and no public IP</td></tr>
<tr><td><a href="#AZ-VM-002">AZ-VM-002</a></td><td>Required</td><td>Enable Trusted Launch with Secure Boot and vTPM</td></tr>
<tr><td><a href="#AZ-VM-003">AZ-VM-003</a></td><td>Required</td><td>Enable encryption at host and use Disk Encryption Sets for CMK</td></tr>
<tr><td><a href="#AZ-VM-004">AZ-VM-004</a></td><td>Recommended</td><td>Install Azure Monitor Agent and configure data collection rules</td></tr>
<tr><td><a href="#AZ-VM-005">AZ-VM-005</a></td><td>Recommended</td><td>Enable automatic OS patching with AutomaticByPlatform mode</td></tr>
</tbody>
</table>

<hr />

## AZ-VM-001
Deploy VMs with managed identity, SSH key auth (Linux), and no public IP

**Severity:** Required  
**Rationale:** Managed identity eliminates credential management; SSH keys prevent brute-force attacks; no public IP reduces attack surface  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/networkInterfaces</td><td>nic-vm</td><td>Network interface with NSG association and no public IP</td></tr>
<tr><td>Microsoft.Compute/diskEncryptionSets</td><td>des-cmk</td><td>Disk Encryption Set with customer-managed key for OS and data disks</td></tr>
<tr><td>Microsoft.Network/bastionHosts</td><td>bas-mgmt</td><td>Bastion host for secure remote VM access without public IPs</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-vm</td><td>Diagnostic settings for VM guest OS metrics and boot diagnostics</td></tr>
<tr><td>Microsoft.Compute/virtualMachines/extensions</td><td>AzureMonitorLinuxAgent</td><td>Azure Monitor Agent extension for centralized log and metric collection</td></tr>
</tbody>
</table>

<hr />

## AZ-VM-002
Enable Trusted Launch with Secure Boot and vTPM

**Severity:** Required  
**Rationale:** Trusted Launch protects against boot-level attacks with measured boot, secure boot, and vTPM  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## AZ-VM-003
Enable encryption at host and use Disk Encryption Sets for CMK

**Severity:** Required  
**Rationale:** Encryption at host ensures temp disks and caches are encrypted; CMK provides key control  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Compute/virtualMachines

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Compute/diskEncryptionSets</td><td>des-cmk</td><td>Disk Encryption Set with customer-managed key for VM disk encryption</td></tr>
<tr><td>Microsoft.KeyVault/vaults</td><td>kv-cmk</td><td>Key Vault storing encryption keys for Disk Encryption Set</td></tr>
</tbody>
</table>

<hr />

## AZ-VM-004
Install Azure Monitor Agent and configure data collection rules

**Severity:** Recommended  
**Rationale:** Azure Monitor Agent replaces the legacy Log Analytics agent and enables centralized log collection  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Compute/virtualMachines

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/dataCollectionRules</td><td>dcr-vm-logs</td><td>Data collection rule defining which logs and metrics to collect from VMs</td></tr>
<tr><td>Microsoft.Insights/dataCollectionRuleAssociations</td><td>dcra-vm</td><td>Association linking the data collection rule to the VM</td></tr>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as the destination for VM telemetry</td></tr>
</tbody>
</table>

<hr />

## AZ-VM-005
Enable automatic OS patching with AutomaticByPlatform mode

**Severity:** Recommended  
**Rationale:** Automatic patching ensures VMs receive security updates without manual intervention  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

<hr />
