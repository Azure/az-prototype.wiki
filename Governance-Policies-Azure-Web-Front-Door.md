# Front Door
Governance policies for Front Door

**Domain:** `azure-web`

### Patterns

| Name | Description |
| ---- | ----------- |
| Front Door Premium with WAF and private link | Global load balancer with WAF protection, private link origins, and HTTPS enforcement |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy Front Door without WAF policy | Always associate a WAF policy with all Front Door endpoints |
| Do not use HTTP for origin connections | Set originHostHeader and enforce HTTPS with TLS 1.2 minimum for all origins |

### References

- [Azure Front Door documentation](https://learn.microsoft.com/azure/frontdoor/front-door-overview)
- [Front Door WAF policy](https://learn.microsoft.com/azure/web-application-firewall/afds/afds-overview)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-AFD-001](#AZ-AFD-001)</span> | Required | Deploy Azure Front Door Premium with managed identity, WAF policy, and end-to-end TLS |
| <span style="text-wrap:nowrap;">[AZ-AFD-002](#AZ-AFD-002)</span> | Required | Enforce HTTPS-only with TLS 1.2 minimum and redirect HTTP to HTTPS |
| <span style="text-wrap:nowrap;">[AZ-AFD-003](#AZ-AFD-003)</span> | Required | Use private link origins for backend connectivity (Premium SKU) |
| <span style="text-wrap:nowrap;">[AZ-AFD-004](#AZ-AFD-004)</span> | Recommended | Configure caching rules with appropriate TTLs per content type |

<hr />

## AZ-AFD-001
Deploy Azure Front Door Premium with managed identity, WAF policy, and end-to-end TLS

**Severity:** Required  
**Rationale:** Front Door is the global entry point; WAF protects against OWASP threats and DDoS; Premium enables private link origins  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/frontDoors

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/afdEndpoints</span> | <span style="text-wrap:nowrap;">afd-endpoint</span> | Front Door endpoint for routing traffic |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">security-policy</span> | WAF security policy association for the Front Door endpoint |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/originGroups</span> | <span style="text-wrap:nowrap;">origin-group</span> | Origin group with health probes and load balancing configuration |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/originGroups/origins</span> | <span style="text-wrap:nowrap;">origin</span> | Private link-enabled origin for secure backend connectivity (Premium SKU) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-afd</span> | Diagnostic settings for access logs, WAF logs, and health probe logs |

<hr />

## AZ-AFD-002
Enforce HTTPS-only with TLS 1.2 minimum and redirect HTTP to HTTPS

**Severity:** Required  
**Rationale:** HTTP traffic is unencrypted and subject to interception  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/frontDoors

<hr />

## AZ-AFD-003
Use private link origins for backend connectivity (Premium SKU)

**Severity:** Required  
**Rationale:** Private link origins eliminate public exposure of backend services  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/frontDoors

<hr />

## AZ-AFD-004
Configure caching rules with appropriate TTLs per content type

**Severity:** Recommended  
**Rationale:** Proper caching reduces origin load, improves latency, and lowers costs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/frontDoors

<hr />
