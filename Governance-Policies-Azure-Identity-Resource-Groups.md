# Resource Groups
Governance policies for Resource Groups

**Domain:** `azure-identity`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Resource Group with tags</td><td>Standard resource group with required tags and parameterized location</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not hardcode resource group location</td><td>Use a variable/parameter for location to enable multi-region deployment</td></tr>
<tr><td>Do not create resource groups without tags</td><td>Always include project, environment, owner, and created_by tags</td></tr>
<tr><td>Do not put all resources in a single resource group</td><td>Separate by lifecycle boundary — shared infrastructure vs application resources</td></tr>
</tbody>
</table>

### References

- [Resource group design](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-setup-guide/organize-resources)
- [Tagging strategy](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)
- [Naming conventions](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-RG-001">AZ-RG-001</a></td><td>Required</td><td>Create Resource Group with required tags and location from variable</td></tr>
<tr><td><a href="#AZ-RG-002">AZ-RG-002</a></td><td>Required</td><td>Include mandatory tags: project, environment, owner, created_by</td></tr>
<tr><td><a href="#AZ-RG-003">AZ-RG-003</a></td><td>Required</td><td>Set Bicep targetScope to subscription when creating resource groups</td></tr>
<tr><td><a href="#AZ-RG-004">AZ-RG-004</a></td><td>Recommended</td><td>Use naming convention: rg-{project}-{environment}-{location}</td></tr>
<tr><td><a href="#AZ-RG-005">AZ-RG-005</a></td><td>Recommended</td><td>Create separate resource groups for different lifecycle boundaries</td></tr>
</tbody>
</table>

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
