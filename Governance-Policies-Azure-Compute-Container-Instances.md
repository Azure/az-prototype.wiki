# Container Instances
Governance policies for Container Instances

**Domain:** `azure-compute`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>ACI with VNet injection and managed identity</td><td>Private container group with VNet integration, managed identity for ACR pull, and encrypted secrets</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy containers with public IP addresses</td><td>Use VNet injection with ipAddress.type=Private and subnetIds</td></tr>
<tr><td>Do not use registry passwords for image pull</td><td>Use managed identity with AcrPull role assignment on the container registry</td></tr>
</tbody>
</table>

### References

- [Azure Container Instances documentation](https://learn.microsoft.com/azure/container-instances/container-instances-overview)
- [ACI VNet deployment](https://learn.microsoft.com/azure/container-instances/container-instances-vnet)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-ACI-001">AZ-ACI-001</a></td><td>Required</td><td>Deploy Azure Container Instances with managed identity, VNet injection, and no public IP</td></tr>
<tr><td><a href="#AZ-ACI-002">AZ-ACI-002</a></td><td>Required</td><td>Use secure environment variables or Key Vault references for secrets</td></tr>
<tr><td><a href="#AZ-ACI-003">AZ-ACI-003</a></td><td>Recommended</td><td>Set resource limits and requests on all containers</td></tr>
<tr><td><a href="#AZ-ACI-004">AZ-ACI-004</a></td><td>Recommended</td><td>Pull images from a private registry using managed identity</td></tr>
</tbody>
</table>

<hr />

## AZ-ACI-001
Deploy Azure Container Instances with managed identity, VNet injection, and no public IP

**Severity:** Required  
**Rationale:** ACI containers often run batch or integration tasks; VNet injection prevents public exposure, managed identity removes credential needs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerInstance/containerGroups

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.ContainerRegistry/registries</td><td>Container Registry</td><td>Private container registry for image storage — use managed identity for image pull</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-aci</td><td>Diagnostic settings to route container logs and events to Log Analytics</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>AcrPull role</td><td>RBAC role assignment granting ACI managed identity the AcrPull role on the container registry</td></tr>
</tbody>
</table>

<hr />

## AZ-ACI-002
Use secure environment variables or Key Vault references for secrets

**Severity:** Required  
**Rationale:** Plain-text environment variables are visible in container group definitions; secure variables are encrypted at rest  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ContainerInstance/containerGroups

<hr />

## AZ-ACI-003
Set resource limits and requests on all containers

**Severity:** Recommended  
**Rationale:** Resource limits prevent noisy-neighbor issues and ensure predictable performance  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerInstance/containerGroups

<hr />

## AZ-ACI-004
Pull images from a private registry using managed identity

**Severity:** Recommended  
**Rationale:** Public registry pulls are subject to rate limiting, supply chain attacks, and unavailability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ContainerInstance/containerGroups

<hr />
