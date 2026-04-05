# WAF Policy
Governance policies for Waf Policy

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>WAF policy with OWASP 3.2 and bot protection</td><td>Prevention mode WAF with managed rules, bot protection, and rate limiting</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use Detection mode in production</td><td>Set mode to Prevention to actively block attacks</td></tr>
<tr><td>Do not add broad WAF exclusions without justification</td><td>Add targeted exclusions for specific rules and request fields with documented false positive evidence</td></tr>
</tbody>
</table>

### References

- [Azure WAF on Application Gateway](https://learn.microsoft.com/azure/web-application-firewall/ag/ag-overview)
- [WAF policy configuration](https://learn.microsoft.com/azure/web-application-firewall/ag/policy-overview)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-WAF-001">AZ-WAF-001</a></td><td>Required</td><td>Deploy WAF policy in Prevention mode with OWASP 3.2 managed rule set and bot protection</td></tr>
<tr><td><a href="#AZ-WAF-002">AZ-WAF-002</a></td><td>Required</td><td>Enable request body inspection and set appropriate size limits</td></tr>
<tr><td><a href="#AZ-WAF-003">AZ-WAF-003</a></td><td>Recommended</td><td>Add custom rules for geo-filtering and rate limiting before managed rules</td></tr>
<tr><td><a href="#AZ-WAF-004">AZ-WAF-004</a></td><td>Recommended</td><td>Configure WAF exclusions only for verified false positives with documented justification</td></tr>
</tbody>
</table>

<hr />

## AZ-WAF-001
Deploy WAF policy in Prevention mode with OWASP 3.2 managed rule set and bot protection

**Severity:** Required  
**Rationale:** Detection mode only logs attacks; Prevention mode actively blocks them; OWASP 3.2 covers current threat landscape  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-waf</td><td>Diagnostic settings for WAF logs to monitor blocked requests and rule matches</td></tr>
</tbody>
</table>

<hr />

## AZ-WAF-002
Enable request body inspection and set appropriate size limits

**Severity:** Required  
**Rationale:** Without body inspection, injection attacks in POST payloads bypass the WAF  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies

<hr />

## AZ-WAF-003
Add custom rules for geo-filtering and rate limiting before managed rules

**Severity:** Recommended  
**Rationale:** Custom rules execute first and can block traffic by geography or rate before managed rule processing  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies

<hr />

## AZ-WAF-004
Configure WAF exclusions only for verified false positives with documented justification

**Severity:** Recommended  
**Rationale:** Overly broad exclusions weaken WAF protection; each exclusion must be validated  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies

<hr />
