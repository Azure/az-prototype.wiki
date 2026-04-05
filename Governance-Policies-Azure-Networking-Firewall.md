# Firewall
Governance policies for Firewall

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| Azure Firewall Premium with IDPS and TLS inspection | Hub firewall with Premium policy, threat intelligence in Deny mode, and zone-redundant deployment |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy firewall without a dedicated firewall policy | Always create a firewallPolicy resource and reference it from the firewall |
| Do not set threat intelligence to Off | Set threatIntelMode to Deny for maximum protection |

### References

- [Azure Firewall documentation](https://learn.microsoft.com/azure/firewall/overview)
- [Azure Firewall Premium features](https://learn.microsoft.com/azure/firewall/premium-features)
- [WAF: Azure Firewall service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-firewall)
- [Azure Firewall monitoring](https://learn.microsoft.com/azure/firewall/monitor-firewall)
- [Azure Firewall policy analytics](https://learn.microsoft.com/azure/firewall/policy-analytics)

<hr />

### Checks (9)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-FW-001](#AZ-FW-001)</span> | Required | Deploy Azure Firewall Premium with threat intelligence, IDPS, and TLS inspection |
| <span style="text-wrap:nowrap;">[AZ-FW-002](#AZ-FW-002)</span> | Required | Deploy in zone-redundant configuration across all three availability zones |
| <span style="text-wrap:nowrap;">[AZ-FW-003](#AZ-FW-003)</span> | Required | Enable DNS proxy on the firewall policy for FQDN-based network rules |
| <span style="text-wrap:nowrap;">[AZ-FW-004](#AZ-FW-004)</span> | Recommended | Organize rules into rule collection groups by function (infra, app, network) |
| <span style="text-wrap:nowrap;">[AZ-FW-005](#AZ-FW-005)</span> | Recommended | Use structured firewall log format and send to Log Analytics |
| <span style="text-wrap:nowrap;">[AZ-FW-006](#AZ-FW-006)</span> | Recommended | Monitor SNAT port utilization, firewall health state, throughput, and latency probe metrics |
| <span style="text-wrap:nowrap;">[AZ-FW-007](#AZ-FW-007)</span> | Recommended | Configure at least 5 public IP addresses for deployments susceptible to SNAT port exhaustion |
| <span style="text-wrap:nowrap;">[AZ-FW-008](#AZ-FW-008)</span> | Recommended | Use policy analytics dashboard to identify and optimize firewall policies |
| <span style="text-wrap:nowrap;">[AZ-FW-009](#AZ-FW-009)</span> | Recommended | Place frequently used rules early in rule collection groups to optimize latency |

<hr />

## AZ-FW-001
Deploy Azure Firewall Premium with threat intelligence, IDPS, and TLS inspection

**Severity:** Required  
**Rationale:** Premium SKU provides signature-based IDPS, TLS inspection, and URL filtering beyond Standard capabilities  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/azureFirewalls

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/firewallPolicies</span> | <span style="text-wrap:nowrap;">fw-policy</span> | Firewall policy with IDPS, TLS inspection, and threat intelligence enabled |
| <span style="text-wrap:nowrap;">Microsoft.Network/publicIPAddresses</span> | <span style="text-wrap:nowrap;">pip-fw</span> | Zone-redundant public IP for Azure Firewall |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-fw</span> | Diagnostic settings for firewall logs including network rules, application rules, and threat intelligence |

<hr />

## AZ-FW-002
Deploy in zone-redundant configuration across all three availability zones

**Severity:** Required  
**Rationale:** Zone redundancy ensures firewall availability during zone failures  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/azureFirewalls

<hr />

## AZ-FW-003
Enable DNS proxy on the firewall policy for FQDN-based network rules

**Severity:** Required  
**Rationale:** DNS proxy is required for FQDN filtering in network rules and supports private DNS resolution  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/azureFirewalls

<hr />

## AZ-FW-004
Organize rules into rule collection groups by function (infra, app, network)

**Severity:** Recommended  
**Rationale:** Structured rule organization improves manageability and reduces rule processing time  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/azureFirewalls

<hr />

## AZ-FW-005
Use structured firewall log format and send to Log Analytics

**Severity:** Recommended  
**Rationale:** WAF Operational Excellence: Structured logs make data easy to search, filter, and analyze; latest monitoring tools require this format  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/azureFirewalls

<hr />

## AZ-FW-006
Monitor SNAT port utilization, firewall health state, throughput, and latency probe metrics

**Severity:** Recommended  
**Rationale:** WAF Reliability: These metrics detect when service state degrades, enabling proactive measures to prevent failures  
**Agents:** `cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/azureFirewalls

<hr />

## AZ-FW-007
Configure at least 5 public IP addresses for deployments susceptible to SNAT port exhaustion

**Severity:** Recommended  
**Rationale:** WAF Performance: Each public IP provides 2,496 SNAT ports per backend VMSS instance; 5 IPs increase available ports fivefold  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Network/azureFirewalls

<hr />

## AZ-FW-008
Use policy analytics dashboard to identify and optimize firewall policies

**Severity:** Recommended  
**Rationale:** WAF Performance: Policy analytics identifies potential problems like meeting policy limits, improper rules, and improper IP groups usage, improving security posture and rule-processing performance  
**Agents:** `cloud-architect, security-reviewer`

### Targets

- Microsoft.Network/azureFirewalls

<hr />

## AZ-FW-009
Place frequently used rules early in rule collection groups to optimize latency

**Severity:** Recommended  
**Rationale:** WAF Performance: Azure Firewall processes rules by priority; placing frequently-hit rules first reduces processing latency for common traffic patterns  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Network/azureFirewalls

<hr />
