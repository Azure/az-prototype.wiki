# Firewall
Governance policies for Firewall

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Azure Firewall Premium with IDPS and TLS inspection</td><td>Hub firewall with Premium policy, threat intelligence in Deny mode, and zone-redundant deployment</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy firewall without a dedicated firewall policy</td><td>Always create a firewallPolicy resource and reference it from the firewall</td></tr>
<tr><td>Do not set threat intelligence to Off</td><td>Set threatIntelMode to Deny for maximum protection</td></tr>
</tbody>
</table>

### References

- [Azure Firewall documentation](https://learn.microsoft.com/azure/firewall/overview)
- [Azure Firewall Premium features](https://learn.microsoft.com/azure/firewall/premium-features)
- [WAF: Azure Firewall service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-firewall)
- [Azure Firewall monitoring](https://learn.microsoft.com/azure/firewall/monitor-firewall)
- [Azure Firewall policy analytics](https://learn.microsoft.com/azure/firewall/policy-analytics)

<hr />

### Checks (9)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-FW-001">AZ-FW-001</a></td><td>Required</td><td>Deploy Azure Firewall Premium with threat intelligence, IDPS, and TLS inspection</td></tr>
<tr><td><a href="#AZ-FW-002">AZ-FW-002</a></td><td>Required</td><td>Deploy in zone-redundant configuration across all three availability zones</td></tr>
<tr><td><a href="#AZ-FW-003">AZ-FW-003</a></td><td>Required</td><td>Enable DNS proxy on the firewall policy for FQDN-based network rules</td></tr>
<tr><td><a href="#AZ-FW-004">AZ-FW-004</a></td><td>Recommended</td><td>Organize rules into rule collection groups by function (infra, app, network)</td></tr>
<tr><td><a href="#AZ-FW-005">AZ-FW-005</a></td><td>Recommended</td><td>Use structured firewall log format and send to Log Analytics</td></tr>
<tr><td><a href="#AZ-FW-006">AZ-FW-006</a></td><td>Recommended</td><td>Monitor SNAT port utilization, firewall health state, throughput, and latency probe metrics</td></tr>
<tr><td><a href="#AZ-FW-007">AZ-FW-007</a></td><td>Recommended</td><td>Configure at least 5 public IP addresses for deployments susceptible to SNAT port exhaustion</td></tr>
<tr><td><a href="#AZ-FW-008">AZ-FW-008</a></td><td>Recommended</td><td>Use policy analytics dashboard to identify and optimize firewall policies</td></tr>
<tr><td><a href="#AZ-FW-009">AZ-FW-009</a></td><td>Recommended</td><td>Place frequently used rules early in rule collection groups to optimize latency</td></tr>
</tbody>
</table>

<hr />

## AZ-FW-001
Deploy Azure Firewall Premium with threat intelligence, IDPS, and TLS inspection

**Severity:** Required  
**Rationale:** Premium SKU provides signature-based IDPS, TLS inspection, and URL filtering beyond Standard capabilities  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/azureFirewalls

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/firewallPolicies</td><td>fw-policy</td><td>Firewall policy with IDPS, TLS inspection, and threat intelligence enabled</td></tr>
<tr><td>Microsoft.Network/publicIPAddresses</td><td>pip-fw</td><td>Zone-redundant public IP for Azure Firewall</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-fw</td><td>Diagnostic settings for firewall logs including network rules, application rules, and threat intelligence</td></tr>
</tbody>
</table>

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
