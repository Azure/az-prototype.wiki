# Bastion
Governance policies for Bastion

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| Azure Bastion Standard with full security | Standard SKU Bastion with dedicated subnet, NSG, and diagnostics |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not expose VM RDP/SSH ports directly to the internet | Use Azure Bastion as a managed jump host for all remote access |
| Do not deploy Bastion without an NSG on AzureBastionSubnet | Apply NSG with mandatory Bastion rules per Microsoft documentation |

### References

- [Azure Bastion documentation](https://learn.microsoft.com/azure/bastion/bastion-overview)
- [NSG rules for Azure Bastion](https://learn.microsoft.com/azure/bastion/bastion-nsg)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-BAS-001](#AZ-BAS-001)</span> | Required | Deploy Azure Bastion with Standard SKU for production workloads |
| <span style="text-wrap:nowrap;">[AZ-BAS-002](#AZ-BAS-002)</span> | Required | Create a dedicated AzureBastionSubnet with minimum /26 prefix and required NSG |
| <span style="text-wrap:nowrap;">[AZ-BAS-003](#AZ-BAS-003)</span> | Required | Configure NSG on AzureBastionSubnet with mandatory inbound and outbound rules |
| <span style="text-wrap:nowrap;">[AZ-BAS-004](#AZ-BAS-004)</span> | Recommended | Enable diagnostic settings for Bastion audit and session logs |

<hr />

## AZ-BAS-001
Deploy Azure Bastion with Standard SKU for production workloads

**Severity:** Required  
**Rationale:** Standard SKU provides native client support, IP-based connections, shareable links, and Kerberos auth  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/bastionHosts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/publicIPAddresses</span> | <span style="text-wrap:nowrap;">pip-bastion</span> | Standard SKU static public IP for Bastion frontend |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks/subnets</span> | <span style="text-wrap:nowrap;">AzureBastionSubnet</span> | Dedicated AzureBastionSubnet with /26 or larger CIDR |
| <span style="text-wrap:nowrap;">Microsoft.Network/networkSecurityGroups</span> | <span style="text-wrap:nowrap;">nsg-bastion</span> | NSG on AzureBastionSubnet with required Bastion inbound/outbound rules |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-bastion</span> | Diagnostic settings routing Bastion session logs to Log Analytics |

<hr />

## AZ-BAS-002
Create a dedicated AzureBastionSubnet with minimum /26 prefix and required NSG

**Severity:** Required  
**Rationale:** Azure Bastion requires a specifically named subnet with minimum size and mandatory NSG rules  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/bastionHosts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/networkSecurityGroups</span> | <span style="text-wrap:nowrap;">nsg-bastion</span> | NSG with required inbound/outbound rules for AzureBastionSubnet |

<hr />

## AZ-BAS-003
Configure NSG on AzureBastionSubnet with mandatory inbound and outbound rules

**Severity:** Required  
**Rationale:** Azure Bastion requires specific ports for GatewayManager, HTTPS ingress, and data plane communication  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/bastionHosts

<hr />

## AZ-BAS-004
Enable diagnostic settings for Bastion audit and session logs

**Severity:** Recommended  
**Rationale:** Audit logs track who connected to which VM, required for compliance  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/bastionHosts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Bastion diagnostic logs |

<hr />
