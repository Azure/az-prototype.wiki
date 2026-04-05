# WAF Policy
Governance policies for Waf Policy

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| WAF policy with OWASP 3.2 and bot protection | Prevention mode WAF with managed rules, bot protection, and rate limiting |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use Detection mode in production | Set mode to Prevention to actively block attacks |
| Do not add broad WAF exclusions without justification | Add targeted exclusions for specific rules and request fields with documented false positive evidence |

### References

- [Azure WAF on Application Gateway](https://learn.microsoft.com/azure/web-application-firewall/ag/ag-overview)
- [WAF policy configuration](https://learn.microsoft.com/azure/web-application-firewall/ag/policy-overview)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-WAF-001](#AZ-WAF-001)</span> | Required | Deploy WAF policy in Prevention mode with OWASP 3.2 managed rule set and bot protection |
| <span style="text-wrap:nowrap;">[AZ-WAF-002](#AZ-WAF-002)</span> | Required | Enable request body inspection and set appropriate size limits |
| <span style="text-wrap:nowrap;">[AZ-WAF-003](#AZ-WAF-003)</span> | Recommended | Add custom rules for geo-filtering and rate limiting before managed rules |
| <span style="text-wrap:nowrap;">[AZ-WAF-004](#AZ-WAF-004)</span> | Recommended | Configure WAF exclusions only for verified false positives with documented justification |

<hr />

## AZ-WAF-001
Deploy WAF policy in Prevention mode with OWASP 3.2 managed rule set and bot protection

**Severity:** Required  
**Rationale:** Detection mode only logs attacks; Prevention mode actively blocks them; OWASP 3.2 covers current threat landscape  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-waf</span> | Diagnostic settings for WAF logs to monitor blocked requests and rule matches |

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
