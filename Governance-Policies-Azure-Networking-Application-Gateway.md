# Application Gateway
Governance policies for Application Gateway

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Application Gateway WAF v2 with HTTPS and zone redundancy</td><td>Full WAF_v2 deployment with autoscaling, WAF policy, and diagnostics</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy Application Gateway v1</td><td>Use v2 SKU with WAF for autoscaling, zone redundancy, and web protection</td></tr>
<tr><td>Do not run WAF in Detection mode for production</td><td>Use Prevention mode to actively block malicious requests</td></tr>
</tbody>
</table>

### References

- [Application Gateway documentation](https://learn.microsoft.com/azure/application-gateway/overview)
- [WAF on Application Gateway](https://learn.microsoft.com/azure/web-application-firewall/ag/ag-overview)
- [WAF: Application Gateway service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-application-gateway)
- [Application Gateway autoscaling](https://learn.microsoft.com/azure/application-gateway/application-gateway-autoscaling-zone-redundant)
- [Application Gateway Key Vault integration](https://learn.microsoft.com/azure/application-gateway/key-vault-certs)

<hr />

### Checks (8)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-AGW-001">AZ-AGW-001</a></td><td>Required</td><td>Deploy Application Gateway v2 with WAF_v2 SKU for web application protection</td></tr>
<tr><td><a href="#AZ-AGW-002">AZ-AGW-002</a></td><td>Required</td><td>Configure WAF policy in Prevention mode with OWASP 3.2 ruleset</td></tr>
<tr><td><a href="#AZ-AGW-003">AZ-AGW-003</a></td><td>Required</td><td>Enforce TLS 1.2+ with strong SSL policy for all HTTPS listeners</td></tr>
<tr><td><a href="#AZ-AGW-004">AZ-AGW-004</a></td><td>Recommended</td><td>Enable diagnostic settings for access logs, performance logs, and WAF logs</td></tr>
<tr><td><a href="#AZ-AGW-005">AZ-AGW-005</a></td><td>Recommended</td><td>Configure autoscaling with appropriate minimum and maximum instance counts</td></tr>
<tr><td><a href="#AZ-AGW-006">AZ-AGW-006</a></td><td>Recommended</td><td>Integrate Application Gateway with Key Vault for SSL/TLS certificate management</td></tr>
<tr><td><a href="#AZ-AGW-007">AZ-AGW-007</a></td><td>Recommended</td><td>Configure connection draining on backend HTTP settings</td></tr>
<tr><td><a href="#AZ-AGW-008">AZ-AGW-008</a></td><td>Recommended</td><td>Use HTTPS backend health probes with valid certificates</td></tr>
</tbody>
</table>

<hr />

## AZ-AGW-001
Deploy Application Gateway v2 with WAF_v2 SKU for web application protection

**Severity:** Required  
**Rationale:** v2 SKU provides autoscaling, zone redundancy, and WAF v2 includes OWASP CRS and bot protection  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/applicationGateways

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/publicIPAddresses</td><td>pip-agw</td><td>Standard SKU static public IP for Application Gateway frontend listener</td></tr>
<tr><td>Microsoft.Network/virtualNetworks/subnets</td><td>snet-agw</td><td>Dedicated subnet for Application Gateway (/24 recommended)</td></tr>
<tr><td>Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies</td><td>waf-policy</td><td>WAF policy with OWASP CRS rules for Application Gateway protection</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-agw</td><td>Diagnostic settings routing access logs and WAF logs to Log Analytics</td></tr>
<tr><td>Microsoft.ManagedIdentity/userAssignedIdentities</td><td>id-agw</td><td>User-assigned identity for Application Gateway Key Vault SSL certificate access</td></tr>
</tbody>
</table>

<hr />

## AZ-AGW-002
Configure WAF policy in Prevention mode with OWASP 3.2 ruleset

**Severity:** Required  
**Rationale:** Detection mode only logs; Prevention mode blocks attacks. OWASP 3.2 is the latest stable ruleset  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Network/applicationGateways

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/applicationGateways</td><td>agw</td><td>Application Gateway to associate the WAF policy with</td></tr>
</tbody>
</table>

<hr />

## AZ-AGW-003
Enforce TLS 1.2+ with strong SSL policy for all HTTPS listeners

**Severity:** Required  
**Rationale:** Older TLS versions and weak cipher suites are vulnerable to downgrade attacks  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Network/applicationGateways

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.KeyVault/vaults</td><td>kv-certs</td><td>Key Vault storing SSL/TLS certificates for Application Gateway HTTPS listeners</td></tr>
</tbody>
</table>

<hr />

## AZ-AGW-004
Enable diagnostic settings for access logs, performance logs, and WAF logs

**Severity:** Recommended  
**Rationale:** Access logs are essential for troubleshooting; WAF logs track blocked requests  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/applicationGateways

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for Application Gateway diagnostic logs</td></tr>
</tbody>
</table>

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
