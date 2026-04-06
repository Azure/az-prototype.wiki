# Terraform Resource Group
Ensure resource group azapi_resource blocks have parent_id

**Domain:** `iac`

<hr />

### Checks (1)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#TFM-RG-001">TFM-RG-001</a></td><td>Add parent_id to resource group resources that are missing it</td></tr>
</tbody>
</table>

<hr />

## TFM-RG-001
Add parent_id to resource group resources that are missing it

**Rationale:** The azapi provider requires parent_id on all resources. For resource groups, parent_id must be /subscriptions/${var.subscription_id}. Without it, terraform plan fails immediately.  
**Agents:** `terraform-agent`

### Targets

<ul><li>Microsoft.Resources/resourceGroups</li></ul>

**Type:** Structured  
**Search:** `'azapi_resource for resourceGroups without parent_id'`  
**Replace:** `'added parent_id'`  
**Handler:** `add_resource_group_parent_id`

<hr />
