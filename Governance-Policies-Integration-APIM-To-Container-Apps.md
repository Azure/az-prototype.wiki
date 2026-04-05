# APIM To Container Apps
Governance policies for Apim To Container Apps

**Domain:** `integration`

### Patterns

| Name | Description |
| ---- | ----------- |
| APIM backend with managed identity | Configure APIM backend pointing to internal Container App |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not expose Container App endpoints directly to the internet | Use APIM as the gateway; set Container App ingress to internal |

### References

- [APIM with Container Apps](https://learn.microsoft.com/azure/api-management/integrate-container-app)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[CC-INT-APIM-001](#CC-INT-APIM-001)</span> | Required | Route all external API traffic through API Management |
| <span style="text-wrap:nowrap;">[CC-INT-APIM-002](#CC-INT-APIM-002)</span> | Required | Use APIM managed identity to authenticate to Container Apps |
| <span style="text-wrap:nowrap;">[CC-INT-APIM-003](#CC-INT-APIM-003)</span> | Recommended | Set Container App ingress to internal-only when fronted by APIM |
| <span style="text-wrap:nowrap;">[CC-INT-APIM-004](#CC-INT-APIM-004)</span> | Recommended | Configure APIM caching policies for read-heavy endpoints |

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
