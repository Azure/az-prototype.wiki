# Automation
Governance policies for Automation

**Domain:** `azure-management`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Automation account with managed identity and private endpoint</td><td>Secure Automation account with no public access, managed identity, and Log Analytics integration</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use Run As accounts for runbook authentication</td><td>Use system-assigned managed identity with RBAC role assignments</td></tr>
<tr><td>Do not store secrets in plain-text Automation variables</td><td>Use encrypted variables or Key Vault references accessed via managed identity</td></tr>
</tbody>
</table>

### References

- [Azure Automation documentation](https://learn.microsoft.com/azure/automation/overview)
- [Automation managed identity](https://learn.microsoft.com/azure/automation/automation-security-overview)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-AUTO-001">AZ-AUTO-001</a></td><td>Required</td><td>Deploy Azure Automation account with managed identity, disabled public access, and encryption</td></tr>
<tr><td><a href="#AZ-AUTO-002">AZ-AUTO-002</a></td><td>Required</td><td>Use managed identity for all runbook authentication instead of Run As accounts</td></tr>
<tr><td><a href="#AZ-AUTO-003">AZ-AUTO-003</a></td><td>Recommended</td><td>Link Automation account to Log Analytics workspace for job log aggregation</td></tr>
<tr><td><a href="#AZ-AUTO-004">AZ-AUTO-004</a></td><td>Recommended</td><td>Use encrypted Automation variables or Key Vault references for sensitive configuration</td></tr>
</tbody>
</table>

<hr />

## AZ-AUTO-001
Deploy Azure Automation account with managed identity, disabled public access, and encryption

**Severity:** Required  
**Rationale:** Automation accounts execute privileged runbooks; managed identity eliminates Run As account credentials  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Automation/automationAccounts

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-automation</td><td>Private endpoint for Automation account to secure webhook and DSC endpoints</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.azure-automation.net</td><td>Private DNS zone for Automation account private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-automation</td><td>Diagnostic settings to route job logs, DSC logs, and runbook output to Log Analytics</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Automation Contributor</td><td>RBAC role assignment for automation account management</td></tr>
</tbody>
</table>

<hr />

## AZ-AUTO-002
Use managed identity for all runbook authentication instead of Run As accounts

**Severity:** Required  
**Rationale:** Run As accounts use certificates that must be rotated; managed identity is automatic and auditable  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Automation/automationAccounts

<hr />

## AZ-AUTO-003
Link Automation account to Log Analytics workspace for job log aggregation

**Severity:** Recommended  
**Rationale:** Linked workspace enables centralized monitoring of runbook execution and failure analysis  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Automation/automationAccounts

<hr />

## AZ-AUTO-004
Use encrypted Automation variables or Key Vault references for sensitive configuration

**Severity:** Recommended  
**Rationale:** Plain-text variables are visible to account contributors; encrypted variables add a protection layer  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Automation/automationAccounts

<hr />
