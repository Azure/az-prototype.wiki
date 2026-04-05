# Fabric
Governance policies for Fabric

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Fabric capacity with admin governance | Fabric capacity with limited administrators, audit logging, and cost controls |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not over-provision Fabric capacity | Start with smallest SKU (F2 for dev, F64+ for production) and scale based on CU utilization |
| Do not leave tenant settings at defaults | Explicitly configure data export restrictions, guest access, and sharing controls |

### References

- [Microsoft Fabric documentation](https://learn.microsoft.com/fabric/get-started/microsoft-fabric-overview)
- [Fabric administration and governance](https://learn.microsoft.com/fabric/admin/admin-overview)

<hr />

### Checks (5)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-FAB-001](#AZ-FAB-001)</span> | Required | Deploy Microsoft Fabric capacity with managed identity and appropriate SKU sizing |
| <span style="text-wrap:nowrap;">[AZ-FAB-002](#AZ-FAB-002)</span> | Required | Configure Fabric tenant settings for data exfiltration prevention and guest access control |
| <span style="text-wrap:nowrap;">[AZ-FAB-003](#AZ-FAB-003)</span> | Required | Enable Fabric audit logging and route to Log Analytics |
| <span style="text-wrap:nowrap;">[AZ-FAB-004](#AZ-FAB-004)</span> | Recommended | Configure auto-pause and auto-resume for cost optimization |
| <span style="text-wrap:nowrap;">[AZ-FAB-005](#AZ-FAB-005)</span> | Recommended | Use managed private endpoints for secure data source connectivity |

<hr />

## AZ-FAB-001
Deploy Microsoft Fabric capacity with managed identity and appropriate SKU sizing

**Severity:** Required  
**Rationale:** Fabric capacity is the compute foundation; proper sizing prevents over-provisioning and cost overruns  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Fabric/capacities

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-fabric</span> | Diagnostic settings for Fabric capacity operation logs |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Fabric Capacity Contributor</span> | RBAC role assignment for Fabric capacity management — separate from workspace permissions |

<hr />

## AZ-FAB-002
Configure Fabric tenant settings for data exfiltration prevention and guest access control

**Severity:** Required  
**Rationale:** Tenant settings control data sharing, export, and external collaboration — misconfiguration leads to data leakage  
**Agents:** `cloud-architect, security-reviewer`

### Targets

- Microsoft.Fabric/capacities

<hr />

## AZ-FAB-003
Enable Fabric audit logging and route to Log Analytics

**Severity:** Required  
**Rationale:** Audit logs track data access, sharing, and workspace changes for compliance and security monitoring  
**Agents:** `cloud-architect, security-reviewer, monitoring-agent`

### Targets

- Microsoft.Fabric/capacities

<hr />

## AZ-FAB-004
Configure auto-pause and auto-resume for cost optimization

**Severity:** Recommended  
**Rationale:** Fabric capacities incur cost even when idle; auto-pause reduces spend during off-hours  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Fabric/capacities

<hr />

## AZ-FAB-005
Use managed private endpoints for secure data source connectivity

**Severity:** Recommended  
**Rationale:** Managed private endpoints eliminate public exposure of on-premises and Azure data sources  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Fabric/capacities

<hr />
