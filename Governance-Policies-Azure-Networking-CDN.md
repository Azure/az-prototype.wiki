# CDN
Governance policies for Cdn

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| CDN Standard with HTTPS enforcement and compression | CDN profile with HTTPS-only delivery, compression, caching rules, and diagnostic logging |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not allow HTTP content delivery | Set isHttpAllowed to false or configure HTTP-to-HTTPS redirect rule |
| Do not cache authenticated or user-specific content | Use appropriate Cache-Control headers and bypass caching for authenticated requests |

### References

- [Azure CDN documentation](https://learn.microsoft.com/azure/cdn/cdn-overview)
- [CDN caching rules](https://learn.microsoft.com/azure/cdn/cdn-caching-rules)

<hr />

### Checks (5)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-CDN-001](#AZ-CDN-001)</span> | Required | Deploy Azure CDN Standard profile with HTTPS enforcement and optimized caching |
| <span style="text-wrap:nowrap;">[AZ-CDN-002](#AZ-CDN-002)</span> | Required | Enforce HTTPS-only delivery with HTTP-to-HTTPS redirect |
| <span style="text-wrap:nowrap;">[AZ-CDN-003](#AZ-CDN-003)</span> | Recommended | Enable compression for text-based content types |
| <span style="text-wrap:nowrap;">[AZ-CDN-004](#AZ-CDN-004)</span> | Recommended | Configure custom domain with managed HTTPS certificate |
| <span style="text-wrap:nowrap;">[AZ-CDN-005](#AZ-CDN-005)</span> | Recommended | Set appropriate cache TTLs and query string caching behavior |

<hr />

## AZ-CDN-001
Deploy Azure CDN Standard profile with HTTPS enforcement and optimized caching

**Severity:** Required  
**Rationale:** CDN accelerates content delivery globally; HTTPS enforcement prevents content interception  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cdn/profiles

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/endpoints</span> | <span style="text-wrap:nowrap;">cdn-endpoint</span> | CDN endpoint with HTTPS enforcement and caching rules |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/endpoints/customDomains</span> | <span style="text-wrap:nowrap;">custom-domain</span> | Custom domain with managed HTTPS certificate for branded content delivery |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-cdn</span> | Diagnostic settings for CDN access logs and core analytics |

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
