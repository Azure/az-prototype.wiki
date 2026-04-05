# Container Registry
Governance policies for Container Registry

**Domain:** `azure-web`

### Patterns

| Name | Description |
| ---- | ----------- |
| Container Registry with private endpoint and RBAC | Complete Container Registry deployment with admin disabled, Premium SKU, private endpoint, DNS, and AcrPull/AcrPush role assignments |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use admin credentials for container registry access | Use managed identity with AcrPull role for pulling and AcrPush role for pushing |
| Do not use Basic or Standard SKU when private endpoints are needed | Use Premium SKU which supports private link, retention policies, and geo-replication |
| Do not store ACR admin password in application configuration | Use identity-based authentication — no credentials needed |

### References

- [Container Registry best practices](https://learn.microsoft.com/azure/container-registry/container-registry-best-practices)
- [Container Registry private link](https://learn.microsoft.com/azure/container-registry/container-registry-private-link)
- [Container Registry authentication](https://learn.microsoft.com/azure/container-registry/container-registry-authentication)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-ACR-001](#AZ-ACR-001)</span> | Required | Create Container Registry with Premium SKU, admin user disabled, and public access disabled. ALWAYS use Premium SKU — it is required for private endpoints, retention policies, and geo-replication. NEVER use Basic or Standard SKU. |
| <span style="text-wrap:nowrap;">[AZ-ACR-002](#AZ-ACR-002)</span> | Required | Use Premium SKU when private endpoints are required |
| <span style="text-wrap:nowrap;">[AZ-ACR-003](#AZ-ACR-003)</span> | Recommended | Enable retention policy for untagged manifests |
| <span style="text-wrap:nowrap;">[AZ-ACR-004](#AZ-ACR-004)</span> | Recommended | Enable diagnostic settings to Log Analytics workspace |

<hr />

## AZ-ACR-001
Create Container Registry with Premium SKU, admin user disabled, and public access disabled. ALWAYS use Premium SKU — it is required for private endpoints, retention policies, and geo-replication. NEVER use Basic or Standard SKU.

**Severity:** Required  
**Rationale:** Admin credentials are a shared secret that cannot be scoped or audited; public access exposes the registry to the internet; Premium SKU is required for private endpoint support  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerRegistry/registries

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-acr</span> | Private endpoint for Container Registry — required when publicNetworkAccess is Disabled (requires Premium SKU) |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.azurecr.io</span> | Private DNS zone for Container Registry private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">AcrPull</span> | AcrPull role (7f951dda-4ed3-4680-a7ca-43fe172d538d) for pulling images — assign to compute identity |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">AcrPush</span> | AcrPush role (8311e382-0749-4cb8-b61a-304f252e45ec) for pushing images — assign to CI/CD identity |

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

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-acr</span> | Diagnostic settings for Container Registry to Log Analytics |

<hr />
