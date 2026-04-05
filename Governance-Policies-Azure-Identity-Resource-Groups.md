# Resource Groups
Governance policies for Resource Groups

**Domain:** `azure-identity`

### Patterns

| Name | Description |
| ---- | ----------- |
| Resource Group with tags | Standard resource group with required tags and parameterized location |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not hardcode resource group location | Use a variable/parameter for location to enable multi-region deployment |
| Do not create resource groups without tags | Always include project, environment, owner, and created_by tags |
| Do not put all resources in a single resource group | Separate by lifecycle boundary — shared infrastructure vs application resources |

### References

- [Resource group design](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-setup-guide/organize-resources)
- [Tagging strategy](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)
- [Naming conventions](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)

<hr />

### Checks (5)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-RG-001](#AZ-RG-001)</span> | Required | Create Resource Group with required tags and location from variable |
| <span style="text-wrap:nowrap;">[AZ-RG-002](#AZ-RG-002)</span> | Required | Include mandatory tags: project, environment, owner, created_by |
| <span style="text-wrap:nowrap;">[AZ-RG-003](#AZ-RG-003)</span> | Required | Set Bicep targetScope to subscription when creating resource groups |
| <span style="text-wrap:nowrap;">[AZ-RG-004](#AZ-RG-004)</span> | Recommended | Use naming convention: rg-{project}-{environment}-{location} |
| <span style="text-wrap:nowrap;">[AZ-RG-005](#AZ-RG-005)</span> | Recommended | Create separate resource groups for different lifecycle boundaries |

<hr />

## AZ-RG-001
Create Resource Group with required tags and location from variable

**Severity:** Required  
**Rationale:** Tags enable cost tracking, ownership identification, and automated governance; location must be parameterized for portability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Resources/resourceGroups

<hr />

## AZ-RG-002
Include mandatory tags: project, environment, owner, created_by

**Severity:** Required  
**Rationale:** These tags are required for cost tracking, environment identification, ownership, and audit trail  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Resources/resourceGroups

<hr />

## AZ-RG-003
Set Bicep targetScope to subscription when creating resource groups

**Severity:** Required  
**Rationale:** Resource groups are subscription-level resources; Bicep defaults to resourceGroup scope which cannot create resource groups  
**Agents:** `bicep-agent`

### Targets

- Microsoft.Resources/resourceGroups

<hr />

## AZ-RG-004
Use naming convention: rg-{project}-{environment}-{location}

**Severity:** Recommended  
**Rationale:** Consistent naming enables automation, scripting, and resource identification  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Resources/resourceGroups

<hr />

## AZ-RG-005
Create separate resource groups for different lifecycle boundaries

**Severity:** Recommended  
**Rationale:** Shared resources (VNet, DNS, Key Vault) should be in a separate resource group from application resources to avoid accidental deletion  
**Agents:** `cloud-architect`

### Targets

- Microsoft.Resources/resourceGroups

<hr />
