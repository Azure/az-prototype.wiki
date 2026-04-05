# DDoS Protection
Governance policies for Ddos Protection

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>DDoS Protection with VNet association and alerts</td><td>DDoS plan associated with VNets, metric alerts on public IPs, and diagnostic logging</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy public-facing services without DDoS Protection</td><td>Create a DDoS Protection Plan and associate with all VNets containing public IPs</td></tr>
<tr><td>Do not skip attack notification alerts</td><td>Configure metric alerts on IfUnderDDoSAttack for all public IP addresses</td></tr>
</tbody>
</table>

### References

- [Azure DDoS Protection overview](https://learn.microsoft.com/azure/ddos-protection/ddos-protection-overview)
- [Configure DDoS diagnostic logging](https://learn.microsoft.com/azure/ddos-protection/diagnostic-logging)

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-DDOS-001">AZ-DDOS-001</a></td><td>Required</td><td>Deploy DDoS Protection Plan and associate with all VNets containing public-facing resources</td></tr>
<tr><td><a href="#AZ-DDOS-002">AZ-DDOS-002</a></td><td>Required</td><td>Configure DDoS attack metric alerts on all public IP addresses</td></tr>
<tr><td><a href="#AZ-DDOS-003">AZ-DDOS-003</a></td><td>Recommended</td><td>Enable DDoS diagnostic logging for attack analytics and post-incident review</td></tr>
</tbody>
</table>

<hr />

## AZ-DDOS-001
Deploy DDoS Protection Plan and associate with all VNets containing public-facing resources

**Severity:** Required  
**Rationale:** DDoS Network Protection provides enhanced mitigation beyond Azure's basic infrastructure protection  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/ddosProtectionPlans

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/virtualNetworks</td><td>VNet DDoS association</td><td>Associate the DDoS Protection Plan with VNets that have public IP addresses</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-ddos</td><td>Diagnostic settings for DDoS mitigation flow logs and attack analytics</td></tr>
<tr><td>Microsoft.Insights/metricAlerts</td><td>alert-ddos</td><td>Metric alert for DDoS attack notifications on public IP addresses</td></tr>
</tbody>
</table>

<hr />

## AZ-DDOS-002
Configure DDoS attack metric alerts on all public IP addresses

**Severity:** Required  
**Rationale:** Immediate notification of DDoS attacks enables rapid response and mitigation tuning  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/ddosProtectionPlans

<hr />

## AZ-DDOS-003
Enable DDoS diagnostic logging for attack analytics and post-incident review

**Severity:** Recommended  
**Rationale:** Diagnostic logs provide attack vectors, dropped packets, and mitigation reports for forensics  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/ddosProtectionPlans

<hr />
