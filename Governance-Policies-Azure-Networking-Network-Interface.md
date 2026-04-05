# Network Interface
Governance policies for Network Interface

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| Network interface with NSG and accelerated networking | Production NIC with mandatory NSG, no public IP, and accelerated networking |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy NICs without a Network Security Group | Always associate an NSG with every NIC or its subnet |
| Do not assign public IP addresses to NICs | Use Azure Bastion for management and internal load balancers for application access |

### References

- [Network interface overview](https://learn.microsoft.com/azure/virtual-network/virtual-network-network-interface)
- [Accelerated networking](https://learn.microsoft.com/azure/virtual-network/accelerated-networking-overview)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-NIC-001](#AZ-NIC-001)</span> | Required | Associate every NIC with a Network Security Group |
| <span style="text-wrap:nowrap;">[AZ-NIC-002](#AZ-NIC-002)</span> | Required | Do not assign public IP addresses directly to network interfaces |
| <span style="text-wrap:nowrap;">[AZ-NIC-003](#AZ-NIC-003)</span> | Recommended | Enable accelerated networking on supported VM sizes |
| <span style="text-wrap:nowrap;">[AZ-NIC-004](#AZ-NIC-004)</span> | Recommended | Use static private IP allocation for infrastructure VMs (domain controllers, DNS servers) |

<hr />

## AZ-NIC-001
Associate every NIC with a Network Security Group

**Severity:** Required  
**Rationale:** NICs without NSGs allow all inbound and outbound traffic by default  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/networkInterfaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/networkSecurityGroups</span> | <span style="text-wrap:nowrap;">nsg-resource</span> | NSG with least-privilege rules |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks/subnets</span> | <span style="text-wrap:nowrap;">snet-resource</span> | Target subnet |

<hr />

## AZ-NIC-002
Do not assign public IP addresses directly to network interfaces

**Severity:** Required  
**Rationale:** Direct public IP assignment bypasses centralized ingress controls and exposes the VM to the internet  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Network/networkInterfaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/bastionHosts</span> | <span style="text-wrap:nowrap;">bas-mgmt</span> | For management access instead of public IPs |
| <span style="text-wrap:nowrap;">Microsoft.Network/loadBalancers</span> | <span style="text-wrap:nowrap;">lb</span> | For application traffic instead of public IPs |

<hr />

## AZ-NIC-003
Enable accelerated networking on supported VM sizes

**Severity:** Recommended  
**Rationale:** Accelerated networking provides up to 30Gbps throughput and lower latency via SR-IOV  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/networkInterfaces

<hr />

## AZ-NIC-004
Use static private IP allocation for infrastructure VMs (domain controllers, DNS servers)

**Severity:** Recommended  
**Rationale:** Dynamic IPs can change on deallocation, breaking dependent services  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/networkInterfaces

<hr />
