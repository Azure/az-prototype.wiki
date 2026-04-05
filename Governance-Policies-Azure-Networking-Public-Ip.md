# Public Ip
Governance policies for Public Ip

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| Standard zone-redundant public IP with DDoS diagnostics | Production-ready public IP with zone redundancy and DDoS monitoring |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use Basic SKU public IPs | Always use Standard SKU — Basic is being retired |
| Do not assign public IPs directly to virtual machines | Use Azure Bastion for management access and internal load balancers for application traffic |

### References

- [Public IP address overview](https://learn.microsoft.com/azure/virtual-network/ip-services/public-ip-addresses)
- [Standard public IP migration](https://learn.microsoft.com/azure/virtual-network/ip-services/public-ip-basic-upgrade-guidance)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-PIP-001](#AZ-PIP-001)</span> | Required | Deploy public IP addresses with Standard SKU and static allocation |
| <span style="text-wrap:nowrap;">[AZ-PIP-002](#AZ-PIP-002)</span> | Required | Deploy zone-redundant public IPs for production workloads |
| <span style="text-wrap:nowrap;">[AZ-PIP-003](#AZ-PIP-003)</span> | Recommended | Minimize the use of public IP addresses — prefer private endpoints and internal load balancers |
| <span style="text-wrap:nowrap;">[AZ-PIP-004](#AZ-PIP-004)</span> | Recommended | Enable diagnostic settings for public IP address DDoS and flow logs |

<hr />

## AZ-PIP-001
Deploy public IP addresses with Standard SKU and static allocation

**Severity:** Required  
**Rationale:** Basic SKU is being retired; Standard SKU is zone-aware and required for Standard LB, NAT Gateway, and Bastion  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/publicIPAddresses

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/ddosProtectionPlans</span> | <span style="text-wrap:nowrap;">ddos-plan</span> | DDoS protection for production workloads |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-udr</span> | Route logs to Log Analytics |

<hr />

## AZ-PIP-002
Deploy zone-redundant public IPs for production workloads

**Severity:** Required  
**Rationale:** Zone-redundant IPs survive zone failures; zonal IPs are pinned to a single zone  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/publicIPAddresses

<hr />

## AZ-PIP-003
Minimize the use of public IP addresses — prefer private endpoints and internal load balancers

**Severity:** Recommended  
**Rationale:** Every public IP is an attack surface; reduce exposure by using private connectivity  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Network/publicIPAddresses

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-service</span> | Replace public endpoints |
| <span style="text-wrap:nowrap;">Microsoft.Network/loadBalancers</span> | <span style="text-wrap:nowrap;">lb-internal</span> | Internal LB instead of public |

<hr />

## AZ-PIP-004
Enable diagnostic settings for public IP address DDoS and flow logs

**Severity:** Recommended  
**Rationale:** Monitor DDoS mitigation events and traffic patterns for security analysis  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/publicIPAddresses

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace |

<hr />
