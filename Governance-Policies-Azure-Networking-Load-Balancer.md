# Load Balancer
Governance policies for Load Balancer

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| Internal Standard Load Balancer with health probes | Standard internal LB with TCP health probes and explicit outbound rules |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use Basic Load Balancer for new deployments | Always use Standard SKU — Basic is being retired |
| Do not rely on implicit SNAT for production outbound connectivity | Use explicit outbound rules or NAT Gateway for deterministic SNAT |

### References

- [Azure Load Balancer documentation](https://learn.microsoft.com/azure/load-balancer/load-balancer-overview)
- [Standard Load Balancer and outbound connections](https://learn.microsoft.com/azure/load-balancer/load-balancer-outbound-connections)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-LB-001](#AZ-LB-001)</span> | Required | Deploy Load Balancer with Standard SKU — Basic SKU is being retired |
| <span style="text-wrap:nowrap;">[AZ-LB-002](#AZ-LB-002)</span> | Required | Enable TCP reset on idle timeout for all load balancing rules |
| <span style="text-wrap:nowrap;">[AZ-LB-003](#AZ-LB-003)</span> | Recommended | Use explicit outbound rules instead of implicit SNAT for outbound connectivity |
| <span style="text-wrap:nowrap;">[AZ-LB-004](#AZ-LB-004)</span> | Recommended | Enable diagnostic settings for Load Balancer health probe and SNAT metrics |

<hr />

## AZ-LB-001
Deploy Load Balancer with Standard SKU — Basic SKU is being retired

**Severity:** Required  
**Rationale:** Basic LB lacks zone redundancy, SLA, backend pool flexibility, and will be retired September 2025  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/loadBalancers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/publicIPAddresses</span> | <span style="text-wrap:nowrap;">pip-lb</span> | Standard SKU static for public LB, omit for internal LB |
| <span style="text-wrap:nowrap;">Microsoft.Network/networkSecurityGroups</span> | <span style="text-wrap:nowrap;">nsg-resource</span> | Required for Standard LB backends — no default allow |
| <span style="text-wrap:nowrap;">Microsoft.Network/loadBalancers/outboundRules</span> | <span style="text-wrap:nowrap;">outbound-rule</span> | Explicit outbound if disableOutboundSnat is true |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-metrics</span> | Route metrics to Log Analytics |

<hr />

## AZ-LB-002
Enable TCP reset on idle timeout for all load balancing rules

**Severity:** Required  
**Rationale:** TCP reset on idle prevents half-open connections that cause application errors  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/loadBalancers

<hr />

## AZ-LB-003
Use explicit outbound rules instead of implicit SNAT for outbound connectivity

**Severity:** Recommended  
**Rationale:** Implicit SNAT has port exhaustion risks; explicit outbound rules give control over SNAT ports  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/loadBalancers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/publicIPAddresses</span> | <span style="text-wrap:nowrap;">pip-outbound</span> | Dedicated outbound public IP |
| <span style="text-wrap:nowrap;">Microsoft.Network/natGateways</span> | <span style="text-wrap:nowrap;">nat-gw</span> | Alternative — use NAT Gateway instead of outbound rules |

<hr />

## AZ-LB-004
Enable diagnostic settings for Load Balancer health probe and SNAT metrics

**Severity:** Recommended  
**Rationale:** Monitor backend health, SNAT port utilization, and data path availability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/loadBalancers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace |

<hr />
