# Fabric
Governance policies for Fabric

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Fabric capacity with admin governance</td><td>Fabric capacity with limited administrators, audit logging, and cost controls</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not over-provision Fabric capacity</td><td>Start with smallest SKU (F2 for dev, F64+ for production) and scale based on CU utilization</td></tr>
<tr><td>Do not leave tenant settings at defaults</td><td>Explicitly configure data export restrictions, guest access, and sharing controls</td></tr>
</tbody>
</table>

### References

- [Microsoft Fabric documentation](https://learn.microsoft.com/fabric/get-started/microsoft-fabric-overview)
- [Fabric administration and governance](https://learn.microsoft.com/fabric/admin/admin-overview)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-FAB-001">AZ-FAB-001</a></td><td>Required</td><td>Deploy Microsoft Fabric capacity with managed identity and appropriate SKU sizing</td></tr>
<tr><td><a href="#AZ-FAB-002">AZ-FAB-002</a></td><td>Required</td><td>Configure Fabric tenant settings for data exfiltration prevention and guest access control</td></tr>
<tr><td><a href="#AZ-FAB-003">AZ-FAB-003</a></td><td>Required</td><td>Enable Fabric audit logging and route to Log Analytics</td></tr>
<tr><td><a href="#AZ-FAB-004">AZ-FAB-004</a></td><td>Recommended</td><td>Configure auto-pause and auto-resume for cost optimization</td></tr>
<tr><td><a href="#AZ-FAB-005">AZ-FAB-005</a></td><td>Recommended</td><td>Use managed private endpoints for secure data source connectivity</td></tr>
</tbody>
</table>

<hr />

## AZ-FAB-001
Deploy Microsoft Fabric capacity with managed identity and appropriate SKU sizing

**Severity:** Required  
**Rationale:** Fabric capacity is the compute foundation; proper sizing prevents over-provisioning and cost overruns  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Fabric/capacities

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-fabric</td><td>Diagnostic settings for Fabric capacity operation logs</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Fabric Capacity Contributor</td><td>RBAC role assignment for Fabric capacity management — separate from workspace permissions</td></tr>
</tbody>
</table>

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
