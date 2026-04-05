# Defender
Governance policies for Defender

**Domain:** `azure-security`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Defender for Cloud with full coverage</td><td>Enable Defender Standard tier on all resource types with auto-provisioning and alert routing</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use Free tier Defender in production</td><td>Enable Standard tier on all resource types used in the deployment</td></tr>
<tr><td>Do not skip security contact configuration</td><td>Configure security contact email with alert notifications enabled</td></tr>
</tbody>
</table>

### References

- [Microsoft Defender for Cloud documentation](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-cloud-introduction)
- [Defender for Cloud pricing tiers](https://learn.microsoft.com/azure/defender-for-cloud/enhanced-security-features-overview)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-DEF-001">AZ-DEF-001</a></td><td>Required</td><td>Enable Microsoft Defender for Cloud on all resource types used in the deployment</td></tr>
<tr><td><a href="#AZ-DEF-002">AZ-DEF-002</a></td><td>Required</td><td>Enable auto-provisioning of security agents and vulnerability assessment</td></tr>
<tr><td><a href="#AZ-DEF-003">AZ-DEF-003</a></td><td>Required</td><td>Configure security contact for alert notifications</td></tr>
<tr><td><a href="#AZ-DEF-004">AZ-DEF-004</a></td><td>Recommended</td><td>Enable continuous export of Defender alerts to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-DEF-001
Enable Microsoft Defender for Cloud on all resource types used in the deployment

**Severity:** Required  
**Rationale:** Defender provides continuous threat detection, vulnerability assessment, and security recommendations  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Security/pricings

<hr />

## AZ-DEF-002
Enable auto-provisioning of security agents and vulnerability assessment

**Severity:** Required  
**Rationale:** Auto-provisioning ensures all new resources are automatically protected  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Security/autoProvisioningSettings

<hr />

## AZ-DEF-003
Configure security contact for alert notifications

**Severity:** Required  
**Rationale:** Security alerts must reach the operations team promptly for incident response  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Security/securityContacts

<hr />

## AZ-DEF-004
Enable continuous export of Defender alerts to Log Analytics

**Severity:** Recommended  
**Rationale:** Continuous export enables SIEM integration, custom alerting, and long-term retention beyond Defender  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer, monitoring-agent`

### Targets

- Microsoft.Security/pricings

<hr />
