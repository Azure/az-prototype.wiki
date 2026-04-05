# Virtual Machines
Governance policies for Virtual Machines

**Domain:** `azure-compute`

### Patterns

| Name | Description |
| ---- | ----------- |
| Production VM with full security baseline | Linux VM with Trusted Launch, CMK encryption, managed identity, and monitoring |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use password authentication for Linux VMs | Use SSH key authentication with disablePasswordAuthentication: true |
| Do not assign public IPs directly to VMs | Use Azure Bastion for management and internal load balancers for application access |
| Do not deploy VMs without encryption at host | Enable encryptionAtHost: true in the security profile |

### References

- [Virtual machines documentation](https://learn.microsoft.com/azure/virtual-machines/overview)
- [Trusted Launch for VMs](https://learn.microsoft.com/azure/virtual-machines/trusted-launch)
- [Azure Monitor Agent](https://learn.microsoft.com/azure/azure-monitor/agents/azure-monitor-agent-overview)

<hr />

### Checks (5)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-VM-001](#AZ-VM-001)</span> | Required | Deploy VMs with managed identity, SSH key auth (Linux), and no public IP |
| <span style="text-wrap:nowrap;">[AZ-VM-002](#AZ-VM-002)</span> | Required | Enable Trusted Launch with Secure Boot and vTPM |
| <span style="text-wrap:nowrap;">[AZ-VM-003](#AZ-VM-003)</span> | Required | Enable encryption at host and use Disk Encryption Sets for CMK |
| <span style="text-wrap:nowrap;">[AZ-VM-004](#AZ-VM-004)</span> | Recommended | Install Azure Monitor Agent and configure data collection rules |
| <span style="text-wrap:nowrap;">[AZ-VM-005](#AZ-VM-005)</span> | Recommended | Enable automatic OS patching with AutomaticByPlatform mode |

<hr />

## AZ-VM-001
Deploy VMs with managed identity, SSH key auth (Linux), and no public IP

**Severity:** Required  
**Rationale:** Managed identity eliminates credential management; SSH keys prevent brute-force attacks; no public IP reduces attack surface  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/networkInterfaces</span> | <span style="text-wrap:nowrap;">nic-vm</span> | Network interface with NSG association and no public IP |
| <span style="text-wrap:nowrap;">Microsoft.Compute/diskEncryptionSets</span> | <span style="text-wrap:nowrap;">des-cmk</span> | Disk Encryption Set with customer-managed key for OS and data disks |
| <span style="text-wrap:nowrap;">Microsoft.Network/bastionHosts</span> | <span style="text-wrap:nowrap;">bas-mgmt</span> | Bastion host for secure remote VM access without public IPs |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-vm</span> | Diagnostic settings for VM guest OS metrics and boot diagnostics |
| <span style="text-wrap:nowrap;">Microsoft.Compute/virtualMachines/extensions</span> | <span style="text-wrap:nowrap;">AzureMonitorLinuxAgent</span> | Azure Monitor Agent extension for centralized log and metric collection |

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

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Compute/diskEncryptionSets</span> | <span style="text-wrap:nowrap;">des-cmk</span> | Disk Encryption Set with customer-managed key for VM disk encryption |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">kv-cmk</span> | Key Vault storing encryption keys for Disk Encryption Set |

<hr />

## AZ-VM-004
Install Azure Monitor Agent and configure data collection rules

**Severity:** Recommended  
**Rationale:** Azure Monitor Agent replaces the legacy Log Analytics agent and enables centralized log collection  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Compute/virtualMachines

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/dataCollectionRules</span> | <span style="text-wrap:nowrap;">dcr-vm-logs</span> | Data collection rule defining which logs and metrics to collect from VMs |
| <span style="text-wrap:nowrap;">Microsoft.Insights/dataCollectionRuleAssociations</span> | <span style="text-wrap:nowrap;">dcra-vm</span> | Association linking the data collection rule to the VM |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as the destination for VM telemetry |

<hr />

## AZ-VM-005
Enable automatic OS patching with AutomaticByPlatform mode

**Severity:** Recommended  
**Rationale:** Automatic patching ensures VMs receive security updates without manual intervention  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

<hr />
