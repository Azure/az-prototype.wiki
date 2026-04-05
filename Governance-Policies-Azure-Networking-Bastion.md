# Bastion
Governance policies for Bastion

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Azure Bastion Standard with full security</td><td>Standard SKU Bastion with dedicated subnet, NSG, and diagnostics</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not expose VM RDP/SSH ports directly to the internet</td><td>Use Azure Bastion as a managed jump host for all remote access</td></tr>
<tr><td>Do not deploy Bastion without an NSG on AzureBastionSubnet</td><td>Apply NSG with mandatory Bastion rules per Microsoft documentation</td></tr>
</tbody>
</table>

### References

- [Azure Bastion documentation](https://learn.microsoft.com/azure/bastion/bastion-overview)
- [NSG rules for Azure Bastion](https://learn.microsoft.com/azure/bastion/bastion-nsg)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-BAS-001">AZ-BAS-001</a></td><td>Required</td><td>Deploy Azure Bastion with Standard SKU for production workloads</td></tr>
<tr><td><a href="#AZ-BAS-002">AZ-BAS-002</a></td><td>Required</td><td>Create a dedicated AzureBastionSubnet with minimum /26 prefix and required NSG</td></tr>
<tr><td><a href="#AZ-BAS-003">AZ-BAS-003</a></td><td>Required</td><td>Configure NSG on AzureBastionSubnet with mandatory inbound and outbound rules</td></tr>
<tr><td><a href="#AZ-BAS-004">AZ-BAS-004</a></td><td>Recommended</td><td>Enable diagnostic settings for Bastion audit and session logs</td></tr>
</tbody>
</table>

<hr />

## AZ-BAS-001
Deploy Azure Bastion with Standard SKU for production workloads

**Severity:** Required  
**Rationale:** Standard SKU provides native client support, IP-based connections, shareable links, and Kerberos auth  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/bastionHosts

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/publicIPAddresses</td><td>pip-bastion</td><td>Standard SKU static public IP for Bastion frontend</td></tr>
<tr><td>Microsoft.Network/virtualNetworks/subnets</td><td>AzureBastionSubnet</td><td>Dedicated AzureBastionSubnet with /26 or larger CIDR</td></tr>
<tr><td>Microsoft.Network/networkSecurityGroups</td><td>nsg-bastion</td><td>NSG on AzureBastionSubnet with required Bastion inbound/outbound rules</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-bastion</td><td>Diagnostic settings routing Bastion session logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-BAS-002
Create a dedicated AzureBastionSubnet with minimum /26 prefix and required NSG

**Severity:** Required  
**Rationale:** Azure Bastion requires a specifically named subnet with minimum size and mandatory NSG rules  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/bastionHosts

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/networkSecurityGroups</td><td>nsg-bastion</td><td>NSG with required inbound/outbound rules for AzureBastionSubnet</td></tr>
</tbody>
</table>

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

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Bastion diagnostic logs</td></tr>
</tbody>
</table>

<hr />
