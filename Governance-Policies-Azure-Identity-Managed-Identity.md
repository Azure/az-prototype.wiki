# Managed Identity
Governance policies for Managed Identity

**Domain:** `azure-identity`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>User-Assigned Managed Identity with RBAC</td><td>Create identity and assign roles to target resources using deterministic names</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use system-assigned identity when multiple resources need shared access</td><td>Use user-assigned managed identity shared across the application boundary</td></tr>
<tr><td>Do not use newGuid() for role assignment names</td><td>Use guid() with deterministic seeds: guid(resourceId, identityId, roleDefId)</td></tr>
<tr><td>Do not create multiple identities for tightly coupled services in the same app</td><td>Share one user-assigned identity per logical application</td></tr>
</tbody>
</table>

### References

- [Managed identities best practices](https://learn.microsoft.com/azure/active-directory/managed-identities-azure-resources/managed-identity-best-practice-recommendations)
- [User-assigned managed identity](https://learn.microsoft.com/azure/active-directory/managed-identities-azure-resources/how-manage-user-assigned-managed-identities)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-MI-001">AZ-MI-001</a></td><td>Required</td><td>Create User-Assigned Managed Identity for shared identity across services</td></tr>
<tr><td><a href="#AZ-MI-002">AZ-MI-002</a></td><td>Required</td><td>Use deterministic names for RBAC role assignments using uuidv5</td></tr>
<tr><td><a href="#AZ-MI-003">AZ-MI-003</a></td><td>Required</td><td>Always output client_id and principal_id from the identity module</td></tr>
<tr><td><a href="#AZ-MI-004">AZ-MI-004</a></td><td>Recommended</td><td>Create one identity per logical application boundary</td></tr>
</tbody>
</table>

<hr />

## AZ-MI-001
Create User-Assigned Managed Identity for shared identity across services

**Severity:** Required  
**Rationale:** User-assigned identities can be shared across multiple resources and survive resource recreation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ManagedIdentity/userAssignedIdentities

<hr />

## AZ-MI-002
Use deterministic names for RBAC role assignments using uuidv5

**Severity:** Required  
**Rationale:** Role assignment names must be GUIDs; uuidv5 generates deterministic UUIDs from a namespace + name, ensuring idempotent deployments  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ManagedIdentity/userAssignedIdentities

<hr />

## AZ-MI-003
Always output client_id and principal_id from the identity module

**Severity:** Required  
**Rationale:** Downstream resources need both IDs: client_id for SDK configuration, principal_id for RBAC assignments  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ManagedIdentity/userAssignedIdentities

<hr />

## AZ-MI-004
Create one identity per logical application boundary

**Severity:** Recommended  
**Rationale:** Sharing identity across all services simplifies RBAC management while maintaining security boundaries per application  
**Agents:** `cloud-architect`

### Targets

- Microsoft.ManagedIdentity/userAssignedIdentities

<hr />
