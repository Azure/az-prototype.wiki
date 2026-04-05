# Automation
Governance policies for Automation

**Domain:** `azure-management`

### Patterns

| Name | Description |
| ---- | ----------- |
| Automation account with managed identity and private endpoint | Secure Automation account with no public access, managed identity, and Log Analytics integration |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use Run As accounts for runbook authentication | Use system-assigned managed identity with RBAC role assignments |
| Do not store secrets in plain-text Automation variables | Use encrypted variables or Key Vault references accessed via managed identity |

### References

- [Azure Automation documentation](https://learn.microsoft.com/azure/automation/overview)
- [Automation managed identity](https://learn.microsoft.com/azure/automation/automation-security-overview)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-AUTO-001](#AZ-AUTO-001)</span> | Required | Deploy Azure Automation account with managed identity, disabled public access, and encryption |
| <span style="text-wrap:nowrap;">[AZ-AUTO-002](#AZ-AUTO-002)</span> | Required | Use managed identity for all runbook authentication instead of Run As accounts |
| <span style="text-wrap:nowrap;">[AZ-AUTO-003](#AZ-AUTO-003)</span> | Recommended | Link Automation account to Log Analytics workspace for job log aggregation |
| <span style="text-wrap:nowrap;">[AZ-AUTO-004](#AZ-AUTO-004)</span> | Recommended | Use encrypted Automation variables or Key Vault references for sensitive configuration |

<hr />

## AZ-AUTO-001
Deploy Azure Automation account with managed identity, disabled public access, and encryption

**Severity:** Required  
**Rationale:** Automation accounts execute privileged runbooks; managed identity eliminates Run As account credentials  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Automation/automationAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-automation</span> | Private endpoint for Automation account to secure webhook and DSC endpoints |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.azure-automation.net</span> | Private DNS zone for Automation account private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-automation</span> | Diagnostic settings to route job logs, DSC logs, and runbook output to Log Analytics |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Automation Contributor</span> | RBAC role assignment for automation account management |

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
