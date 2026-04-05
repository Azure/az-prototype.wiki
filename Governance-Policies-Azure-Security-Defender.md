# Defender
Governance policies for Defender

**Domain:** `azure-security`

### Patterns

| Name | Description |
| ---- | ----------- |
| Defender for Cloud with full coverage | Enable Defender Standard tier on all resource types with auto-provisioning and alert routing |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use Free tier Defender in production | Enable Standard tier on all resource types used in the deployment |
| Do not skip security contact configuration | Configure security contact email with alert notifications enabled |

### References

- [Microsoft Defender for Cloud documentation](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-cloud-introduction)
- [Defender for Cloud pricing tiers](https://learn.microsoft.com/azure/defender-for-cloud/enhanced-security-features-overview)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-DEF-001](#AZ-DEF-001)</span> | Required | Enable Microsoft Defender for Cloud on all resource types used in the deployment |
| <span style="text-wrap:nowrap;">[AZ-DEF-002](#AZ-DEF-002)</span> | Required | Enable auto-provisioning of security agents and vulnerability assessment |
| <span style="text-wrap:nowrap;">[AZ-DEF-003](#AZ-DEF-003)</span> | Required | Configure security contact for alert notifications |
| <span style="text-wrap:nowrap;">[AZ-DEF-004](#AZ-DEF-004)</span> | Recommended | Enable continuous export of Defender alerts to Log Analytics |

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
