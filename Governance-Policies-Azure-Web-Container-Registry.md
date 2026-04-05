# Container Registry
Governance policies for Container Registry

**Domain:** `azure-web`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Container Registry with private endpoint and RBAC</td><td>Complete Container Registry deployment with admin disabled, Premium SKU, private endpoint, DNS, and AcrPull/AcrPush role assignments</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use admin credentials for container registry access</td><td>Use managed identity with AcrPull role for pulling and AcrPush role for pushing</td></tr>
<tr><td>Do not use Basic or Standard SKU when private endpoints are needed</td><td>Use Premium SKU which supports private link, retention policies, and geo-replication</td></tr>
<tr><td>Do not store ACR admin password in application configuration</td><td>Use identity-based authentication — no credentials needed</td></tr>
</tbody>
</table>

### References

- [Container Registry best practices](https://learn.microsoft.com/azure/container-registry/container-registry-best-practices)
- [Container Registry private link](https://learn.microsoft.com/azure/container-registry/container-registry-private-link)
- [Container Registry authentication](https://learn.microsoft.com/azure/container-registry/container-registry-authentication)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-ACR-001">AZ-ACR-001</a></td><td>Required</td><td>Create Container Registry with Premium SKU, admin user disabled, and public access disabled. ALWAYS use Premium SKU — it is required for private endpoints, retention policies, and geo-replication. NEVER use Basic or Standard SKU.</td></tr>
<tr><td><a href="#AZ-ACR-002">AZ-ACR-002</a></td><td>Required</td><td>Use Premium SKU when private endpoints are required</td></tr>
<tr><td><a href="#AZ-ACR-003">AZ-ACR-003</a></td><td>Recommended</td><td>Enable retention policy for untagged manifests</td></tr>
<tr><td><a href="#AZ-ACR-004">AZ-ACR-004</a></td><td>Recommended</td><td>Enable diagnostic settings to Log Analytics workspace</td></tr>
</tbody>
</table>

<hr />

## AZ-ACR-001
Create Container Registry with Premium SKU, admin user disabled, and public access disabled. ALWAYS use Premium SKU — it is required for private endpoints, retention policies, and geo-replication. NEVER use Basic or Standard SKU.

**Severity:** Required  
**Rationale:** Admin credentials are a shared secret that cannot be scoped or audited; public access exposes the registry to the internet; Premium SKU is required for private endpoint support  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerRegistry/registries

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-acr</td><td>Private endpoint for Container Registry — required when publicNetworkAccess is Disabled (requires Premium SKU)</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.azurecr.io</td><td>Private DNS zone for Container Registry private endpoint resolution</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>AcrPull</td><td>AcrPull role (7f951dda-4ed3-4680-a7ca-43fe172d538d) for pulling images — assign to compute identity</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>AcrPush</td><td>AcrPush role (8311e382-0749-4cb8-b61a-304f252e45ec) for pushing images — assign to CI/CD identity</td></tr>
</tbody>
</table>

<hr />

## AZ-ACR-002
Use Premium SKU when private endpoints are required

**Severity:** Required  
**Rationale:** Private endpoints are only available on Premium SKU; Basic and Standard do not support private link  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerRegistry/registries

<hr />

## AZ-ACR-003
Enable retention policy for untagged manifests

**Severity:** Recommended  
**Rationale:** Prevents unbounded storage growth from untagged images; 7-day retention is a good default  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.ContainerRegistry/registries

<hr />

## AZ-ACR-004
Enable diagnostic settings to Log Analytics workspace

**Severity:** Recommended  
**Rationale:** Audit trail for image pull/push operations and repository events  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.ContainerRegistry/registries

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-acr</td><td>Diagnostic settings for Container Registry to Log Analytics</td></tr>
</tbody>
</table>

<hr />
