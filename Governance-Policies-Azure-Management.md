# Azure Management Policies

**4 services, 17 rules**

---

## Automation

**File**: `automation.policy.yaml`
**Services**: automation

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-AUTO-001 | **[required]** Deploy Azure Automation account with managed identity, disabled public access, and encryption<br /><br />NEVER: Never use Run As accounts — they are deprecated; use managed identity<br />NEVER: Never hardcode credentials in runbook scripts or variables<br />NEVER: Never set disableLocalAuth to false — use Microsoft Entra authentication<br />NEVER: Never store secrets as plain-text Automation variables — use encrypted variables or Key Vault<br />NEVER: Never enable public network access without compensating network controls | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-AUTO-002 | **[required]** Use managed identity for all runbook authentication instead of Run As accounts | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-AUTO-003 | **[recommended]** Link Automation account to Log Analytics workspace for job log aggregation | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-AUTO-004 | **[recommended]** Use encrypted Automation variables or Key Vault references for sensitive configuration | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |

### Anti-Patterns

- **Don't**: Do not use Run As accounts for runbook authentication
  **Instead**: Use system-assigned managed identity with RBAC role assignments
- **Don't**: Do not store secrets in plain-text Automation variables
  **Instead**: Use encrypted variables or Key Vault references accessed via managed identity

<details><summary>References</summary>

- [Azure Automation documentation](https://learn.microsoft.com/azure/automation/overview)
- [Automation managed identity](https://learn.microsoft.com/azure/automation/automation-security-overview)

</details>

---

## Communication Services

**File**: `communication-services.policy.yaml`
**Services**: communication-services

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-ACS-001 | **[required]** Deploy Azure Communication Services with managed identity and disabled access key authentication<br /><br />NEVER: Never hardcode ACS access keys or connection strings in application code<br />NEVER: Never distribute access keys to client-side applications — use user access tokens<br />NEVER: Never use AzureManaged domains for production email — use CustomerManaged with verified domains<br />NEVER: Never enable userEngagementTracking without user consent (privacy regulations)<br />NEVER: Never skip data location selection — it determines data residency and compliance boundary | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ACS-002 | **[required]** Set dataLocation to match compliance requirements for data residency | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ACS-003 | **[required]** Use user access tokens for client applications — never expose connection strings to clients | `cloud-architect`, `app-developer` |
| AZ-ACS-004 | **[recommended]** Configure custom domains with DKIM and SPF for email sending | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ACS-005 | **[recommended]** Enable diagnostic logging for all communication modalities | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not embed access keys in client applications
  **Instead**: Use server-side token issuance with CommunicationIdentityClient to generate scoped user tokens
- **Don't**: Do not use Azure-managed domains for production email
  **Instead**: Configure customer-managed domains with DKIM, SPF, and DMARC verification

<details><summary>References</summary>

- [Azure Communication Services documentation](https://learn.microsoft.com/azure/communication-services/overview)
- [ACS authentication best practices](https://learn.microsoft.com/azure/communication-services/concepts/authentication)

</details>

---

## Logic Apps

**File**: `logic-apps.policy.yaml`
**Services**: logic-apps

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-LA-001 | **[required]** Deploy Logic Apps Standard with managed identity, VNet integration, and disabled public access<br /><br />NEVER: Never hardcode connection strings or credentials in workflow parameters<br />NEVER: Never leave accessControl IP restrictions empty in production — use VNet or specific IPs<br />NEVER: Never embed secrets directly in workflow definitions — use Key Vault references<br />NEVER: Never disable managed identity — it is required for secure API connections<br />NEVER: Never use shared access signature (SAS) trigger URLs without IP restrictions | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-LA-002 | **[required]** Use managed identity for all API connections instead of connection strings | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-LA-003 | **[recommended]** Configure IP-based access control for triggers, actions, and management endpoints | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-LA-004 | **[recommended]** Enable diagnostic logging for workflow runs and trigger history | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not hardcode credentials in workflow parameters
  **Instead**: Use managed identity for API connections and Key Vault references for secrets
- **Don't**: Do not expose trigger URLs without access restrictions
  **Instead**: Configure allowedCallerIpAddresses to restrict trigger invocation

<details><summary>References</summary>

- [Logic Apps security overview](https://learn.microsoft.com/azure/logic-apps/logic-apps-securing-a-logic-app)
- [Logic Apps managed identity](https://learn.microsoft.com/azure/logic-apps/authenticate-with-managed-identity)

</details>

---

## Managed Grafana

**File**: `managed-grafana.policy.yaml`
**Services**: managed-grafana

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-GRF-001 | **[required]** Deploy Azure Managed Grafana with managed identity, deterministic outbound IP, and no public access<br /><br />NEVER: Never enable API key authentication — use Microsoft Entra auth via managed identity<br />NEVER: Never set publicNetworkAccess to Enabled without compensating network controls<br />NEVER: Never grant Grafana Admin to all users — use Viewer/Editor for least privilege<br />NEVER: Never hardcode data source credentials — use managed identity for Azure Monitor data sources<br />NEVER: Never use Essential tier for production — it lacks zone redundancy, private link, and SMTP support | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-GRF-002 | **[required]** Disable API key authentication — use Microsoft Entra ID only | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-GRF-003 | **[recommended]** Enable zone redundancy for high availability | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-GRF-004 | **[recommended]** Grant Grafana managed identity Monitoring Reader role on all data sources | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not enable API key authentication
  **Instead**: Set apiKey to Disabled and use Microsoft Entra ID authentication
- **Don't**: Do not configure data sources with stored credentials
  **Instead**: Use managed identity with Monitoring Reader role for Azure Monitor data sources

<details><summary>References</summary>

- [Azure Managed Grafana documentation](https://learn.microsoft.com/azure/managed-grafana/overview)
- [Managed Grafana authentication](https://learn.microsoft.com/azure/managed-grafana/how-to-authentication-permissions)

</details>

---
