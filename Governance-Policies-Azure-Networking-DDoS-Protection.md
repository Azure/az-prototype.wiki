# DDoS Protection
Governance policies for Ddos Protection

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| DDoS Protection with VNet association and alerts | DDoS plan associated with VNets, metric alerts on public IPs, and diagnostic logging |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy public-facing services without DDoS Protection | Create a DDoS Protection Plan and associate with all VNets containing public IPs |
| Do not skip attack notification alerts | Configure metric alerts on IfUnderDDoSAttack for all public IP addresses |

### References

- [Azure DDoS Protection overview](https://learn.microsoft.com/azure/ddos-protection/ddos-protection-overview)
- [Configure DDoS diagnostic logging](https://learn.microsoft.com/azure/ddos-protection/diagnostic-logging)

<hr />

### Checks (3)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-DDOS-001](#AZ-DDOS-001)</span> | Required | Deploy DDoS Protection Plan and associate with all VNets containing public-facing resources |
| <span style="text-wrap:nowrap;">[AZ-DDOS-002](#AZ-DDOS-002)</span> | Required | Configure DDoS attack metric alerts on all public IP addresses |
| <span style="text-wrap:nowrap;">[AZ-DDOS-003](#AZ-DDOS-003)</span> | Recommended | Enable DDoS diagnostic logging for attack analytics and post-incident review |

<hr />

## AZ-DDOS-001
Deploy DDoS Protection Plan and associate with all VNets containing public-facing resources

**Severity:** Required  
**Rationale:** DDoS Network Protection provides enhanced mitigation beyond Azure's basic infrastructure protection  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/ddosProtectionPlans

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks</span> | <span style="text-wrap:nowrap;">VNet DDoS association</span> | Associate the DDoS Protection Plan with VNets that have public IP addresses |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-ddos</span> | Diagnostic settings for DDoS mitigation flow logs and attack analytics |
| <span style="text-wrap:nowrap;">Microsoft.Insights/metricAlerts</span> | <span style="text-wrap:nowrap;">alert-ddos</span> | Metric alert for DDoS attack notifications on public IP addresses |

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
