# APIM To Container Apps
Governance policies for Apim To Container Apps

**Domain:** `integration`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>APIM backend with managed identity</td><td>Configure APIM backend pointing to internal Container App</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not expose Container App endpoints directly to the internet</td><td>Use APIM as the gateway; set Container App ingress to internal</td></tr>
</tbody>
</table>

### References

- [APIM with Container Apps](https://learn.microsoft.com/azure/api-management/integrate-container-app)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#CC-INT-APIM-001">CC-INT-APIM-001</a></td><td>Required</td><td>Route all external API traffic through API Management</td></tr>
<tr><td><a href="#CC-INT-APIM-002">CC-INT-APIM-002</a></td><td>Required</td><td>Use APIM managed identity to authenticate to Container Apps</td></tr>
<tr><td><a href="#CC-INT-APIM-003">CC-INT-APIM-003</a></td><td>Recommended</td><td>Set Container App ingress to internal-only when fronted by APIM</td></tr>
<tr><td><a href="#CC-INT-APIM-004">CC-INT-APIM-004</a></td><td>Recommended</td><td>Configure APIM caching policies for read-heavy endpoints</td></tr>
</tbody>
</table>

<hr />

## CC-INT-APIM-001
Route all external API traffic through API Management

**Severity:** Required  
**Rationale:** Centralizes auth, rate limiting, and observability  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.ApiManagement/service
- Microsoft.App/containerApps

<hr />

## CC-INT-APIM-002
Use APIM managed identity to authenticate to Container Apps

**Severity:** Required  
**Rationale:** No shared keys or certificates between services  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.ApiManagement/service
- Microsoft.App/containerApps

<hr />

## CC-INT-APIM-003
Set Container App ingress to internal-only when fronted by APIM

**Severity:** Recommended  
**Rationale:** Container App should not be directly accessible from the internet  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.ApiManagement/service
- Microsoft.App/containerApps

<hr />

## CC-INT-APIM-004
Configure APIM caching policies for read-heavy endpoints

**Severity:** Recommended  
**Rationale:** Reduces backend load and improves response latency  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ApiManagement/service
- Microsoft.App/containerApps

<hr />
