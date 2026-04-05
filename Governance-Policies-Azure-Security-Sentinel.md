# Sentinel
Governance policies for Sentinel

**Domain:** `azure-security`

### Patterns

| Name | Description |
| ---- | ----------- |
| Sentinel with core data connectors and Fusion | Dedicated Sentinel workspace with Azure Activity, Entra ID connectors, and Fusion detection |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy Sentinel on a shared operational workspace | Use a dedicated Log Analytics workspace for security monitoring with appropriate retention |
| Do not disable built-in Fusion detection | Keep Fusion enabled as it provides ML-based multi-stage attack correlation |

### References

- [Microsoft Sentinel documentation](https://learn.microsoft.com/azure/sentinel/overview)
- [Sentinel data connectors](https://learn.microsoft.com/azure/sentinel/connect-data-sources)

<hr />

### Checks (5)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-SNTL-001](#AZ-SNTL-001)</span> | Required | Deploy Microsoft Sentinel on a dedicated Log Analytics workspace with onboarding state enabled |
| <span style="text-wrap:nowrap;">[AZ-SNTL-002](#AZ-SNTL-002)</span> | Required | Enable core data connectors for Azure Activity, Entra ID, and Defender for Cloud |
| <span style="text-wrap:nowrap;">[AZ-SNTL-003](#AZ-SNTL-003)</span> | Required | Enable the Fusion alert rule for ML-based multi-stage attack detection |
| <span style="text-wrap:nowrap;">[AZ-SNTL-004](#AZ-SNTL-004)</span> | Recommended | Configure automation rules for common incident response playbooks |
| <span style="text-wrap:nowrap;">[AZ-SNTL-005](#AZ-SNTL-005)</span> | Recommended | Set up workspace-level RBAC with Microsoft Sentinel-specific roles |

<hr />

## AZ-SNTL-001
Deploy Microsoft Sentinel on a dedicated Log Analytics workspace with onboarding state enabled

**Severity:** Required  
**Rationale:** Sentinel requires an onboarded Log Analytics workspace for security event correlation and threat detection  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.SecurityInsights/settings

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.SecurityInsights/dataConnectors</span> | <span style="text-wrap:nowrap;">Azure Activity data connector</span> | Data connector for Azure Activity logs — baseline for subscription-level event monitoring |
| <span style="text-wrap:nowrap;">Microsoft.SecurityInsights/alertRules</span> | <span style="text-wrap:nowrap;">Fusion alert rule</span> | Built-in Fusion rule for multi-stage attack detection using ML correlation |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Microsoft Sentinel Responder / Reader</span> | RBAC role assignments for SOC analysts and security responders |

<hr />

## AZ-SNTL-002
Enable core data connectors for Azure Activity, Entra ID, and Defender for Cloud

**Severity:** Required  
**Rationale:** Data connectors feed Sentinel with security signals; missing connectors create blind spots  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.SecurityInsights/settings

<hr />

## AZ-SNTL-003
Enable the Fusion alert rule for ML-based multi-stage attack detection

**Severity:** Required  
**Rationale:** Fusion uses ML to correlate low-fidelity signals across data sources into high-confidence incidents  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.SecurityInsights/settings

<hr />

## AZ-SNTL-004
Configure automation rules for common incident response playbooks

**Severity:** Recommended  
**Rationale:** Automation rules reduce mean time to respond by executing playbooks on incident creation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.SecurityInsights/settings

<hr />

## AZ-SNTL-005
Set up workspace-level RBAC with Microsoft Sentinel-specific roles

**Severity:** Recommended  
**Rationale:** Sentinel-specific roles (Reader, Responder, Contributor) provide appropriate access levels for SOC tiers  
**Agents:** `cloud-architect, security-reviewer`

### Targets

- Microsoft.SecurityInsights/settings

<hr />
