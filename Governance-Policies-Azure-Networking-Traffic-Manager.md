# Traffic Manager
Governance policies for Traffic Manager

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| Traffic Manager with Performance routing and HTTPS monitoring | Multi-region failover with Performance routing and health probes |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use HTTP health monitoring for production endpoints | Always use HTTPS monitoring with a proper health check path |
| Do not use Traffic Manager with a single endpoint | Use at least two endpoints in different regions for high availability |

### References

- [Traffic Manager documentation](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-overview)
- [Traffic Manager routing methods](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-routing-methods)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-TM-001](#AZ-TM-001)</span> | Required | Configure Traffic Manager profile with appropriate routing method and HTTPS monitoring |
| <span style="text-wrap:nowrap;">[AZ-TM-002](#AZ-TM-002)</span> | Required | Configure endpoints with proper priority and geographic constraints |
| <span style="text-wrap:nowrap;">[AZ-TM-003](#AZ-TM-003)</span> | Recommended | Enable diagnostic settings for Traffic Manager profile |
| <span style="text-wrap:nowrap;">[AZ-TM-004](#AZ-TM-004)</span> | Recommended | Use nested profiles for complex routing topologies |

<hr />

## AZ-TM-001
Configure Traffic Manager profile with appropriate routing method and HTTPS monitoring

**Severity:** Required  
**Rationale:** HTTPS monitoring ensures endpoints are reachable and TLS is functional; routing method must match traffic pattern  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/trafficManagerProfiles

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/trafficManagerProfiles/azureEndpoints</span> | <span style="text-wrap:nowrap;">ep-azure</span> | Azure endpoint definitions |
| <span style="text-wrap:nowrap;">Microsoft.Network/trafficManagerProfiles/externalEndpoints</span> | <span style="text-wrap:nowrap;">ep-external</span> | External endpoint definitions |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Route logs to Log Analytics |

<hr />

## AZ-TM-002
Configure endpoints with proper priority and geographic constraints

**Severity:** Required  
**Rationale:** Endpoint configuration determines traffic distribution and failover behavior  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/trafficManagerProfiles

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/trafficManagerProfiles</span> | <span style="text-wrap:nowrap;">tm-profile</span> | Parent profile |
| <span style="text-wrap:nowrap;">Microsoft.Web/sites</span> | <span style="text-wrap:nowrap;">app</span> | Target resources |

<hr />

## AZ-TM-003
Enable diagnostic settings for Traffic Manager profile

**Severity:** Recommended  
**Rationale:** Monitor endpoint health probe results and DNS query patterns  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/trafficManagerProfiles

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace |

<hr />

## AZ-TM-004
Use nested profiles for complex routing topologies

**Severity:** Recommended  
**Rationale:** Nested profiles allow combining routing methods (e.g., Performance at top, Weighted at region level)  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/trafficManagerProfiles

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/trafficManagerProfiles</span> | <span style="text-wrap:nowrap;">tm-child</span> | Child profile |

<hr />
