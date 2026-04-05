# Virtual Network
Governance policies for Virtual Network

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| VNet with delegated subnets and NSGs | Complete VNet deployment with purpose-specific subnets, delegations, and NSGs |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not create subnets without NSGs | Attach an NSG to every subnet |
| Do not use a single large subnet for all services | Create purpose-specific subnets with appropriate delegations |
| Do not use /8 or /16 address spaces for POC | Use /20 or /22 for POC; plan for future growth without waste |

### References

- [Virtual network planning](https://learn.microsoft.com/azure/virtual-network/virtual-network-vnet-plan-design-arm)
- [Network security groups](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview)
- [Subnet delegation](https://learn.microsoft.com/azure/virtual-network/subnet-delegation-overview)

<hr />

### Checks (5)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-VNET-001](#AZ-VNET-001)</span> | Required | Create Virtual Network with planned address space and purpose-specific subnets |
| <span style="text-wrap:nowrap;">[AZ-VNET-002](#AZ-VNET-002)</span> | Required | Create Network Security Groups with explicit rules for every subnet |
| <span style="text-wrap:nowrap;">[AZ-VNET-003](#AZ-VNET-003)</span> | Required | Use proper subnet delegation for Azure services that require it |
| <span style="text-wrap:nowrap;">[AZ-VNET-004](#AZ-VNET-004)</span> | Required | Plan subnet sizes according to service requirements |
| <span style="text-wrap:nowrap;">[AZ-VNET-005](#AZ-VNET-005)</span> | Recommended | Use standard naming convention for subnets: snet-{purpose} |

<hr />

## AZ-VNET-001
Create Virtual Network with planned address space and purpose-specific subnets

**Severity:** Required  
**Rationale:** Address space must be planned to avoid overlap; subnets must be sized for their workload type  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/virtualNetworks

<hr />

## AZ-VNET-002
Create Network Security Groups with explicit rules for every subnet

**Severity:** Required  
**Rationale:** NSGs provide network-level access control; every subnet must have an NSG to enforce least-privilege traffic flow  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/virtualNetworks

<hr />

## AZ-VNET-003
Use proper subnet delegation for Azure services that require it

**Severity:** Required  
**Rationale:** Services like App Service, Container Apps, and others require subnet delegation to function correctly  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/virtualNetworks

<hr />

## AZ-VNET-004
Plan subnet sizes according to service requirements

**Severity:** Required  
**Rationale:** App Service VNet integration needs /26 minimum; Container Apps needs /23 minimum; PE subnets need /27 minimum  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Network/virtualNetworks

<hr />

## AZ-VNET-005
Use standard naming convention for subnets: snet-{purpose}

**Severity:** Recommended  
**Rationale:** Consistent naming enables automation and reduces configuration errors  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/virtualNetworks

<hr />
