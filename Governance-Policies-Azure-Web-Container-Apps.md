# Container Apps
Governance policies for Container Apps

**Domain:** `azure-web`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Container App with Key Vault references</td><td>Use Key Vault references for secrets instead of environment variables</td></tr>
<tr><td>Container App with health probes</td><td>Always configure liveness and readiness probes for reliability</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not store secrets in environment variables or app settings</td><td>Use Key Vault references with managed identity via the secrets array</td></tr>
<tr><td>Do not use admin credentials for container registry</td><td>Use managed identity with AcrPull role assignment</td></tr>
<tr><td>Do not deploy Container Apps without VNet integration</td><td>Always deploy in a VNet-integrated managed environment</td></tr>
</tbody>
</table>

### References

- [Container Apps landing zone accelerator](https://learn.microsoft.com/azure/container-apps/landing-zone-accelerator)
- [Container Apps networking](https://learn.microsoft.com/azure/container-apps/networking)
- [Container Apps health probes](https://learn.microsoft.com/azure/container-apps/health-probes)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-CA-001">AZ-CA-001</a></td><td>Required</td><td>Create Container Apps Environment with VNet integration and Log Analytics</td></tr>
<tr><td><a href="#AZ-CA-002">AZ-CA-002</a></td><td>Required</td><td>Create Container App with user-assigned managed identity, health probes, and Key Vault secret references</td></tr>
<tr><td><a href="#AZ-CA-003">AZ-CA-003</a></td><td>Recommended</td><td>Use consumption plan for dev/test, dedicated for production</td></tr>
<tr><td><a href="#AZ-CA-004">AZ-CA-004</a></td><td>Recommended</td><td>Set min replicas to 0 for non-critical services in dev</td></tr>
<tr><td><a href="#AZ-CA-005">AZ-CA-005</a></td><td>Recommended</td><td>Enable Container Apps system logs and console logs via environment logging</td></tr>
</tbody>
</table>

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

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>AcrPull</td><td>AcrPull role assignment (7f951dda-4ed3-4680-a7ca-43fe172d538d) granting the managed identity permission to pull container images from ACR. Without this, the Container App cannot start — the image pull fails silently.</td></tr>
</tbody>
</table>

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
