# Application Gateway
Governance policies for Application Gateway

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| Application Gateway WAF v2 with HTTPS and zone redundancy | Full WAF_v2 deployment with autoscaling, WAF policy, and diagnostics |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy Application Gateway v1 | Use v2 SKU with WAF for autoscaling, zone redundancy, and web protection |
| Do not run WAF in Detection mode for production | Use Prevention mode to actively block malicious requests |

### References

- [Application Gateway documentation](https://learn.microsoft.com/azure/application-gateway/overview)
- [WAF on Application Gateway](https://learn.microsoft.com/azure/web-application-firewall/ag/ag-overview)
- [WAF: Application Gateway service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-application-gateway)
- [Application Gateway autoscaling](https://learn.microsoft.com/azure/application-gateway/application-gateway-autoscaling-zone-redundant)
- [Application Gateway Key Vault integration](https://learn.microsoft.com/azure/application-gateway/key-vault-certs)

<hr />

### Checks (8)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-AGW-001](#AZ-AGW-001)</span> | Required | Deploy Application Gateway v2 with WAF_v2 SKU for web application protection |
| <span style="text-wrap:nowrap;">[AZ-AGW-002](#AZ-AGW-002)</span> | Required | Configure WAF policy in Prevention mode with OWASP 3.2 ruleset |
| <span style="text-wrap:nowrap;">[AZ-AGW-003](#AZ-AGW-003)</span> | Required | Enforce TLS 1.2+ with strong SSL policy for all HTTPS listeners |
| <span style="text-wrap:nowrap;">[AZ-AGW-004](#AZ-AGW-004)</span> | Recommended | Enable diagnostic settings for access logs, performance logs, and WAF logs |
| <span style="text-wrap:nowrap;">[AZ-AGW-005](#AZ-AGW-005)</span> | Recommended | Configure autoscaling with appropriate minimum and maximum instance counts |
| <span style="text-wrap:nowrap;">[AZ-AGW-006](#AZ-AGW-006)</span> | Recommended | Integrate Application Gateway with Key Vault for SSL/TLS certificate management |
| <span style="text-wrap:nowrap;">[AZ-AGW-007](#AZ-AGW-007)</span> | Recommended | Configure connection draining on backend HTTP settings |
| <span style="text-wrap:nowrap;">[AZ-AGW-008](#AZ-AGW-008)</span> | Recommended | Use HTTPS backend health probes with valid certificates |

<hr />

## AZ-AGW-001
Deploy Application Gateway v2 with WAF_v2 SKU for web application protection

**Severity:** Required  
**Rationale:** v2 SKU provides autoscaling, zone redundancy, and WAF v2 includes OWASP CRS and bot protection  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/applicationGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/publicIPAddresses</span> | <span style="text-wrap:nowrap;">pip-agw</span> | Standard SKU static public IP for Application Gateway frontend listener |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks/subnets</span> | <span style="text-wrap:nowrap;">snet-agw</span> | Dedicated subnet for Application Gateway (/24 recommended) |
| <span style="text-wrap:nowrap;">Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies</span> | <span style="text-wrap:nowrap;">waf-policy</span> | WAF policy with OWASP CRS rules for Application Gateway protection |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-agw</span> | Diagnostic settings routing access logs and WAF logs to Log Analytics |
| <span style="text-wrap:nowrap;">Microsoft.ManagedIdentity/userAssignedIdentities</span> | <span style="text-wrap:nowrap;">id-agw</span> | User-assigned identity for Application Gateway Key Vault SSL certificate access |

<hr />

## AZ-AGW-002
Configure WAF policy in Prevention mode with OWASP 3.2 ruleset

**Severity:** Required  
**Rationale:** Detection mode only logs; Prevention mode blocks attacks. OWASP 3.2 is the latest stable ruleset  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Network/applicationGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/applicationGateways</span> | <span style="text-wrap:nowrap;">agw</span> | Application Gateway to associate the WAF policy with |

<hr />

## AZ-AGW-003
Enforce TLS 1.2+ with strong SSL policy for all HTTPS listeners

**Severity:** Required  
**Rationale:** Older TLS versions and weak cipher suites are vulnerable to downgrade attacks  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Network/applicationGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">kv-certs</span> | Key Vault storing SSL/TLS certificates for Application Gateway HTTPS listeners |

<hr />

## AZ-AGW-004
Enable diagnostic settings for access logs, performance logs, and WAF logs

**Severity:** Recommended  
**Rationale:** Access logs are essential for troubleshooting; WAF logs track blocked requests  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/applicationGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for Application Gateway diagnostic logs |

<hr />

## AZ-AGW-005
Configure autoscaling with appropriate minimum and maximum instance counts

**Severity:** Recommended  
**Rationale:** WAF Performance/Reliability: Autoscaling takes 3-5 minutes to provision new instances; setting a minimum based on average compute units prevents transient latency during traffic spikes  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Network/applicationGateways

<hr />

## AZ-AGW-006
Integrate Application Gateway with Key Vault for SSL/TLS certificate management

**Severity:** Recommended  
**Rationale:** WAF Security: Key Vault provides stronger security, role separation, managed certificate support, and automatic renewal/rotation for SSL certificates  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, security-reviewer`

### Targets

- Microsoft.Network/applicationGateways

<hr />

## AZ-AGW-007
Configure connection draining on backend HTTP settings

**Severity:** Recommended  
**Rationale:** WAF Reliability: Connection draining ensures graceful removal of backend pool members during planned updates, draining existing connections before taking the backend out of rotation  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Network/applicationGateways

<hr />

## AZ-AGW-008
Use HTTPS backend health probes with valid certificates

**Severity:** Recommended  
**Rationale:** HTTP probes send health check data in plaintext; HTTPS ensures backend communication is encrypted  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/applicationGateways

<hr />
