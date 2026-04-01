# Azure Management Policies

**4 services, 17 rules**

---

## Automation

**File**: `automation.policy.yaml`
**Services**: automation

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| AUTO-001 | required | Deploy Azure Automation account with managed identity, disabled public access, and encryption |
| AUTO-002 | required | Use managed identity for all runbook authentication instead of Run As accounts |
| AUTO-003 | recommended | Link Automation account to Log Analytics workspace for job log aggregation |
| AUTO-004 | recommended | Use encrypted Automation variables or Key Vault references for sensitive configuration |

**AUTO-001 Prohibitions:**
- Never use Run As accounts — they are deprecated; use managed identity
- Never hardcode credentials in runbook scripts or variables
- Never set disableLocalAuth to false — use Microsoft Entra authentication
- Never store secrets as plain-text Automation variables — use encrypted variables or Key Vault
- Never enable public network access without compensating network controls

### Anti-Patterns

- **Don't**: Do not use Run As accounts for runbook authentication
  **Instead**: Use system-assigned managed identity with RBAC role assignments
- **Don't**: Do not store secrets in plain-text Automation variables
  **Instead**: Use encrypted variables or Key Vault references accessed via managed identity

### References

- [Azure Automation documentation](https://learn.microsoft.com/azure/automation/overview)
- [Automation managed identity](https://learn.microsoft.com/azure/automation/automation-security-overview)

---

## Communication Services

**File**: `communication-services.policy.yaml`
**Services**: communication-services

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| ACS-001 | required | Deploy Azure Communication Services with managed identity and disabled access key authentication |
| ACS-002 | required | Set dataLocation to match compliance requirements for data residency |
| ACS-003 | required | Use user access tokens for client applications — never expose connection strings to clients |
| ACS-004 | recommended | Configure custom domains with DKIM and SPF for email sending |
| ACS-005 | recommended | Enable diagnostic logging for all communication modalities |

**ACS-001 Prohibitions:**
- Never hardcode ACS access keys or connection strings in application code
- Never distribute access keys to client-side applications — use user access tokens
- Never use AzureManaged domains for production email — use CustomerManaged with verified domains
- Never enable userEngagementTracking without user consent (privacy regulations)
- Never skip data location selection — it determines data residency and compliance boundary

### Anti-Patterns

- **Don't**: Do not embed access keys in client applications
  **Instead**: Use server-side token issuance with CommunicationIdentityClient to generate scoped user tokens
- **Don't**: Do not use Azure-managed domains for production email
  **Instead**: Configure customer-managed domains with DKIM, SPF, and DMARC verification

### References

- [Azure Communication Services documentation](https://learn.microsoft.com/azure/communication-services/overview)
- [ACS authentication best practices](https://learn.microsoft.com/azure/communication-services/concepts/authentication)

---

## Logic Apps

**File**: `logic-apps.policy.yaml`
**Services**: logic-apps

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| LA-001 | required | Deploy Logic Apps Standard with managed identity, VNet integration, and disabled public access |
| LA-002 | required | Use managed identity for all API connections instead of connection strings |
| LA-003 | recommended | Configure IP-based access control for triggers, actions, and management endpoints |
| LA-004 | recommended | Enable diagnostic logging for workflow runs and trigger history |

**LA-001 Prohibitions:**
- Never hardcode connection strings or credentials in workflow parameters
- Never leave accessControl IP restrictions empty in production — use VNet or specific IPs
- Never embed secrets directly in workflow definitions — use Key Vault references
- Never disable managed identity — it is required for secure API connections
- Never use shared access signature (SAS) trigger URLs without IP restrictions

### Anti-Patterns

- **Don't**: Do not hardcode credentials in workflow parameters
  **Instead**: Use managed identity for API connections and Key Vault references for secrets
- **Don't**: Do not expose trigger URLs without access restrictions
  **Instead**: Configure allowedCallerIpAddresses to restrict trigger invocation

### References

- [Logic Apps security overview](https://learn.microsoft.com/azure/logic-apps/logic-apps-securing-a-logic-app)
- [Logic Apps managed identity](https://learn.microsoft.com/azure/logic-apps/authenticate-with-managed-identity)

---

## Managed Grafana

**File**: `managed-grafana.policy.yaml`
**Services**: managed-grafana

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| GRF-001 | required | Deploy Azure Managed Grafana with managed identity, deterministic outbound IP, and no public access |
| GRF-002 | required | Disable API key authentication — use Microsoft Entra ID only |
| GRF-003 | recommended | Enable zone redundancy for high availability |
| GRF-004 | recommended | Grant Grafana managed identity Monitoring Reader role on all data sources |

**GRF-001 Prohibitions:**
- Never enable API key authentication — use Microsoft Entra auth via managed identity
- Never set publicNetworkAccess to Enabled without compensating network controls
- Never grant Grafana Admin to all users — use Viewer/Editor for least privilege
- Never hardcode data source credentials — use managed identity for Azure Monitor data sources
- Never use Essential tier for production — it lacks zone redundancy, private link, and SMTP support

### Anti-Patterns

- **Don't**: Do not enable API key authentication
  **Instead**: Set apiKey to Disabled and use Microsoft Entra ID authentication
- **Don't**: Do not configure data sources with stored credentials
  **Instead**: Use managed identity with Monitoring Reader role for Azure Monitor data sources

### References

- [Azure Managed Grafana documentation](https://learn.microsoft.com/azure/managed-grafana/overview)
- [Managed Grafana authentication](https://learn.microsoft.com/azure/managed-grafana/how-to-authentication-permissions)

---
