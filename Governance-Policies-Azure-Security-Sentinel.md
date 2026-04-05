# Sentinel
Governance policies for Sentinel

**Domain:** `azure-security`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Sentinel with core data connectors and Fusion</td><td>Dedicated Sentinel workspace with Azure Activity, Entra ID connectors, and Fusion detection</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy Sentinel on a shared operational workspace</td><td>Use a dedicated Log Analytics workspace for security monitoring with appropriate retention</td></tr>
<tr><td>Do not disable built-in Fusion detection</td><td>Keep Fusion enabled as it provides ML-based multi-stage attack correlation</td></tr>
</tbody>
</table>

### References

- [Microsoft Sentinel documentation](https://learn.microsoft.com/azure/sentinel/overview)
- [Sentinel data connectors](https://learn.microsoft.com/azure/sentinel/connect-data-sources)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-SNTL-001">AZ-SNTL-001</a></td><td>Required</td><td>Deploy Microsoft Sentinel on a dedicated Log Analytics workspace with onboarding state enabled</td></tr>
<tr><td><a href="#AZ-SNTL-002">AZ-SNTL-002</a></td><td>Required</td><td>Enable core data connectors for Azure Activity, Entra ID, and Defender for Cloud</td></tr>
<tr><td><a href="#AZ-SNTL-003">AZ-SNTL-003</a></td><td>Required</td><td>Enable the Fusion alert rule for ML-based multi-stage attack detection</td></tr>
<tr><td><a href="#AZ-SNTL-004">AZ-SNTL-004</a></td><td>Recommended</td><td>Configure automation rules for common incident response playbooks</td></tr>
<tr><td><a href="#AZ-SNTL-005">AZ-SNTL-005</a></td><td>Recommended</td><td>Set up workspace-level RBAC with Microsoft Sentinel-specific roles</td></tr>
</tbody>
</table>

<hr />

## AZ-SNTL-001
Deploy Microsoft Sentinel on a dedicated Log Analytics workspace with onboarding state enabled

**Severity:** Required  
**Rationale:** Sentinel requires an onboarded Log Analytics workspace for security event correlation and threat detection  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.SecurityInsights/settings

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.SecurityInsights/dataConnectors</td><td>Azure Activity data connector</td><td>Data connector for Azure Activity logs — baseline for subscription-level event monitoring</td></tr>
<tr><td>Microsoft.SecurityInsights/alertRules</td><td>Fusion alert rule</td><td>Built-in Fusion rule for multi-stage attack detection using ML correlation</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Microsoft Sentinel Responder / Reader</td><td>RBAC role assignments for SOC analysts and security responders</td></tr>
</tbody>
</table>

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
