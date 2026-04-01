# Azure Identity Policies

**2 services, 9 rules**

---

## Managed Identity

**File**: `managed-identity.policy.yaml`
**Services**: managed-identity

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-MI-001 | **[required]** Create User-Assigned Managed Identity for shared identity across services<br /><br />NEVER: NEVER use system-assigned identity as the sole identity for multi-resource architectures — use user-assigned for shared access<br />NEVER: NEVER hardcode principal IDs — always reference the identity resource output | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-MI-002 | **[required]** Use deterministic names for RBAC role assignments using uuidv5<br /><br />NEVER: NEVER use uuid() for role assignment names — it generates a new random UUID every plan, causing unnecessary replacements<br />NEVER: NEVER use guid() in Terraform — it does not exist; use uuidv5() instead<br />NEVER: NEVER hardcode role assignment GUIDs as literal strings — always generate deterministically with uuidv5 | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-MI-003 | **[required]** Always output client_id and principal_id from the identity module | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-MI-004 | **[recommended]** Create one identity per logical application boundary | `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not use system-assigned identity when multiple resources need shared access
  **Instead**: Use user-assigned managed identity shared across the application boundary
- **Don't**: Do not use newGuid() for role assignment names
  **Instead**: Use guid() with deterministic seeds: guid(resourceId, identityId, roleDefId)
- **Don't**: Do not create multiple identities for tightly coupled services in the same app
  **Instead**: Share one user-assigned identity per logical application

<details><summary>References</summary>

- [Managed identities best practices](https://learn.microsoft.com/azure/active-directory/managed-identities-azure-resources/managed-identity-best-practice-recommendations)
- [User-assigned managed identity](https://learn.microsoft.com/azure/active-directory/managed-identities-azure-resources/how-manage-user-assigned-managed-identities)

</details>

---

## Resource Groups

**File**: `resource-groups.policy.yaml`
**Services**: resource-group

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-RG-001 | **[required]** Create Resource Group with required tags and location from variable<br /><br />NEVER: NEVER hardcode the location — always use a variable (var.location in Terraform, location parameter in Bicep)<br />NEVER: NEVER create a resource group without tags<br />NEVER: NEVER hardcode the resource group name — always use a variable | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-RG-002 | **[required]** Include mandatory tags: project, environment, owner, created_by<br /><br />NEVER: NEVER omit the project tag — it identifies which POC this resource group belongs to<br />NEVER: NEVER omit the environment tag — it distinguishes dev/staging/prod resources<br />NEVER: NEVER omit the owner tag — it identifies who is responsible for the resource group | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-RG-003 | **[required]** Set Bicep targetScope to subscription when creating resource groups<br /><br />NEVER: NEVER omit targetScope = 'subscription' in the Bicep file that creates resource groups | `bicep-agent` |
| AZ-RG-004 | **[recommended]** Use naming convention: rg-{project}-{environment}-{location} | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| AZ-RG-005 | **[recommended]** Create separate resource groups for different lifecycle boundaries | `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not hardcode resource group location
  **Instead**: Use a variable/parameter for location to enable multi-region deployment
- **Don't**: Do not create resource groups without tags
  **Instead**: Always include project, environment, owner, and created_by tags
- **Don't**: Do not put all resources in a single resource group
  **Instead**: Separate by lifecycle boundary — shared infrastructure vs application resources

<details><summary>References</summary>

- [Resource group design](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-setup-guide/organize-resources)
- [Tagging strategy](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)
- [Naming conventions](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)

</details>

---
