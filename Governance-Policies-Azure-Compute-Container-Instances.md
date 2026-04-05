# Container Instances
Governance policies for Container Instances

**Domain:** `azure-compute`

### Patterns

| Name | Description |
| ---- | ----------- |
| ACI with VNet injection and managed identity | Private container group with VNet integration, managed identity for ACR pull, and encrypted secrets |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy containers with public IP addresses | Use VNet injection with ipAddress.type=Private and subnetIds |
| Do not use registry passwords for image pull | Use managed identity with AcrPull role assignment on the container registry |

### References

- [Azure Container Instances documentation](https://learn.microsoft.com/azure/container-instances/container-instances-overview)
- [ACI VNet deployment](https://learn.microsoft.com/azure/container-instances/container-instances-vnet)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-ACI-001](#AZ-ACI-001)</span> | Required | Deploy Azure Container Instances with managed identity, VNet injection, and no public IP |
| <span style="text-wrap:nowrap;">[AZ-ACI-002](#AZ-ACI-002)</span> | Required | Use secure environment variables or Key Vault references for secrets |
| <span style="text-wrap:nowrap;">[AZ-ACI-003](#AZ-ACI-003)</span> | Recommended | Set resource limits and requests on all containers |
| <span style="text-wrap:nowrap;">[AZ-ACI-004](#AZ-ACI-004)</span> | Recommended | Pull images from a private registry using managed identity |

<hr />

## AZ-ACI-001
Deploy Azure Container Instances with managed identity, VNet injection, and no public IP

**Severity:** Required  
**Rationale:** ACI containers often run batch or integration tasks; VNet injection prevents public exposure, managed identity removes credential needs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerInstance/containerGroups

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.ContainerRegistry/registries</span> | <span style="text-wrap:nowrap;">Container Registry</span> | Private container registry for image storage — use managed identity for image pull |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-aci</span> | Diagnostic settings to route container logs and events to Log Analytics |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">AcrPull role</span> | RBAC role assignment granting ACI managed identity the AcrPull role on the container registry |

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
