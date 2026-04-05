# Container Apps
Governance policies for Container Apps

**Domain:** `azure-web`

### Patterns

| Name | Description |
| ---- | ----------- |
| Container App with Key Vault references | Use Key Vault references for secrets instead of environment variables |
| Container App with health probes | Always configure liveness and readiness probes for reliability |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not store secrets in environment variables or app settings | Use Key Vault references with managed identity via the secrets array |
| Do not use admin credentials for container registry | Use managed identity with AcrPull role assignment |
| Do not deploy Container Apps without VNet integration | Always deploy in a VNet-integrated managed environment |

### References

- [Container Apps landing zone accelerator](https://learn.microsoft.com/azure/container-apps/landing-zone-accelerator)
- [Container Apps networking](https://learn.microsoft.com/azure/container-apps/networking)
- [Container Apps health probes](https://learn.microsoft.com/azure/container-apps/health-probes)

<hr />

### Checks (5)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-CA-001](#AZ-CA-001)</span> | Required | Create Container Apps Environment with VNet integration and Log Analytics |
| <span style="text-wrap:nowrap;">[AZ-CA-002](#AZ-CA-002)</span> | Required | Create Container App with user-assigned managed identity, health probes, and Key Vault secret references |
| <span style="text-wrap:nowrap;">[AZ-CA-003](#AZ-CA-003)</span> | Recommended | Use consumption plan for dev/test, dedicated for production |
| <span style="text-wrap:nowrap;">[AZ-CA-004](#AZ-CA-004)</span> | Recommended | Set min replicas to 0 for non-critical services in dev |
| <span style="text-wrap:nowrap;">[AZ-CA-005](#AZ-CA-005)</span> | Recommended | Enable Container Apps system logs and console logs via environment logging |

<hr />

## AZ-CA-001
Create Container Apps Environment with VNet integration and Log Analytics

**Severity:** Required  
**Rationale:** Network isolation is mandatory; environment-level logging enables centralized observability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.App/managedEnvironments

<hr />

## AZ-CA-002
Create Container App with user-assigned managed identity, health probes, and Key Vault secret references

**Severity:** Required  
**Rationale:** User-assigned identity enables shared identity across services; probes ensure reliability; Key Vault refs eliminate secret sprawl  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.App/containerApps

<hr />

## AZ-CA-003
Use consumption plan for dev/test, dedicated for production

**Severity:** Recommended  
**Rationale:** Cost optimization without sacrificing production reliability  
**Agents:** `cloud-architect, cost-analyst`

### Targets

- Microsoft.App/containerApps

<hr />

## AZ-CA-004
Set min replicas to 0 for non-critical services in dev

**Severity:** Recommended  
**Rationale:** Avoids unnecessary spend during idle periods  
**Agents:** `terraform-agent, bicep-agent, cost-analyst`

### Targets

- Microsoft.App/containerApps

<hr />

## AZ-CA-005
Enable Container Apps system logs and console logs via environment logging

**Severity:** Recommended  
**Rationale:** Container Apps require explicit log configuration for stdout/stderr capture  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, monitoring-agent`

### Targets

- Microsoft.App/managedEnvironments

<hr />
