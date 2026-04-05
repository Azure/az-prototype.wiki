# CDN
Governance policies for Cdn

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>CDN Standard with HTTPS enforcement and compression</td><td>CDN profile with HTTPS-only delivery, compression, caching rules, and diagnostic logging</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not allow HTTP content delivery</td><td>Set isHttpAllowed to false or configure HTTP-to-HTTPS redirect rule</td></tr>
<tr><td>Do not cache authenticated or user-specific content</td><td>Use appropriate Cache-Control headers and bypass caching for authenticated requests</td></tr>
</tbody>
</table>

### References

- [Azure CDN documentation](https://learn.microsoft.com/azure/cdn/cdn-overview)
- [CDN caching rules](https://learn.microsoft.com/azure/cdn/cdn-caching-rules)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-CDN-001">AZ-CDN-001</a></td><td>Required</td><td>Deploy Azure CDN Standard profile with HTTPS enforcement and optimized caching</td></tr>
<tr><td><a href="#AZ-CDN-002">AZ-CDN-002</a></td><td>Required</td><td>Enforce HTTPS-only delivery with HTTP-to-HTTPS redirect</td></tr>
<tr><td><a href="#AZ-CDN-003">AZ-CDN-003</a></td><td>Recommended</td><td>Enable compression for text-based content types</td></tr>
<tr><td><a href="#AZ-CDN-004">AZ-CDN-004</a></td><td>Recommended</td><td>Configure custom domain with managed HTTPS certificate</td></tr>
<tr><td><a href="#AZ-CDN-005">AZ-CDN-005</a></td><td>Recommended</td><td>Set appropriate cache TTLs and query string caching behavior</td></tr>
</tbody>
</table>

<hr />

## AZ-CDN-001
Deploy Azure CDN Standard profile with HTTPS enforcement and optimized caching

**Severity:** Required  
**Rationale:** CDN accelerates content delivery globally; HTTPS enforcement prevents content interception  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cdn/profiles

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Cdn/profiles/endpoints</td><td>cdn-endpoint</td><td>CDN endpoint with HTTPS enforcement and caching rules</td></tr>
<tr><td>Microsoft.Cdn/profiles/endpoints/customDomains</td><td>custom-domain</td><td>Custom domain with managed HTTPS certificate for branded content delivery</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-cdn</td><td>Diagnostic settings for CDN access logs and core analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-CDN-002
Enforce HTTPS-only delivery with HTTP-to-HTTPS redirect

**Severity:** Required  
**Rationale:** HTTP content delivery is subject to interception and modification (content injection)  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cdn/profiles

<hr />

## AZ-CDN-003
Enable compression for text-based content types

**Severity:** Recommended  
**Rationale:** Compression reduces bandwidth consumption and improves page load time by 50-70% for text content  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cdn/profiles

<hr />

## AZ-CDN-004
Configure custom domain with managed HTTPS certificate

**Severity:** Recommended  
**Rationale:** Managed certificates auto-renew and eliminate manual certificate management overhead  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cdn/profiles

<hr />

## AZ-CDN-005
Set appropriate cache TTLs and query string caching behavior

**Severity:** Recommended  
**Rationale:** Proper caching configuration maximizes cache hit ratio and reduces origin load  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cdn/profiles

<hr />
