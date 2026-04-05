# Front Door
Governance policies for Front Door

**Domain:** `azure-web`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Front Door Premium with WAF and private link</td><td>Global load balancer with WAF protection, private link origins, and HTTPS enforcement</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy Front Door without WAF policy</td><td>Always associate a WAF policy with all Front Door endpoints</td></tr>
<tr><td>Do not use HTTP for origin connections</td><td>Set originHostHeader and enforce HTTPS with TLS 1.2 minimum for all origins</td></tr>
</tbody>
</table>

### References

- [Azure Front Door documentation](https://learn.microsoft.com/azure/frontdoor/front-door-overview)
- [Front Door WAF policy](https://learn.microsoft.com/azure/web-application-firewall/afds/afds-overview)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-AFD-001">AZ-AFD-001</a></td><td>Required</td><td>Deploy Azure Front Door Premium with managed identity, WAF policy, and end-to-end TLS</td></tr>
<tr><td><a href="#AZ-AFD-002">AZ-AFD-002</a></td><td>Required</td><td>Enforce HTTPS-only with TLS 1.2 minimum and redirect HTTP to HTTPS</td></tr>
<tr><td><a href="#AZ-AFD-003">AZ-AFD-003</a></td><td>Required</td><td>Use private link origins for backend connectivity (Premium SKU)</td></tr>
<tr><td><a href="#AZ-AFD-004">AZ-AFD-004</a></td><td>Recommended</td><td>Configure caching rules with appropriate TTLs per content type</td></tr>
</tbody>
</table>

<hr />

## AZ-AFD-001
Deploy Azure Front Door Premium with managed identity, WAF policy, and end-to-end TLS

**Severity:** Required  
**Rationale:** Front Door is the global entry point; WAF protects against OWASP threats and DDoS; Premium enables private link origins  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cdn/profiles

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Cdn/profiles/afdEndpoints</td><td>afd-endpoint</td><td>Front Door endpoint for routing traffic</td></tr>
<tr><td>Microsoft.Cdn/profiles/securityPolicies</td><td>security-policy</td><td>WAF security policy association for the Front Door endpoint</td></tr>
<tr><td>Microsoft.Cdn/profiles/originGroups</td><td>origin-group</td><td>Origin group with health probes and load balancing configuration</td></tr>
<tr><td>Microsoft.Cdn/profiles/originGroups/origins</td><td>origin</td><td>Private link-enabled origin for secure backend connectivity (Premium SKU)</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-afd</td><td>Diagnostic settings for access logs, WAF logs, and health probe logs</td></tr>
</tbody>
</table>

<hr />

## AZ-AFD-002
Enforce HTTPS-only with TLS 1.2 minimum and redirect HTTP to HTTPS

**Severity:** Required  
**Rationale:** HTTP traffic is unencrypted and subject to interception  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cdn/profiles

<hr />

## AZ-AFD-003
Use private link origins for backend connectivity (Premium SKU)

**Severity:** Required  
**Rationale:** Private link origins eliminate public exposure of backend services  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cdn/profiles

<hr />

## AZ-AFD-004
Configure caching rules with appropriate TTLs per content type

**Severity:** Recommended  
**Rationale:** Proper caching reduces origin load, improves latency, and lowers costs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cdn/profiles

<hr />
