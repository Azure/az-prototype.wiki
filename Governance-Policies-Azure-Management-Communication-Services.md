# Communication Services
Governance policies for Communication Services

**Domain:** `azure-management`

### Patterns

| Name | Description |
| ---- | ----------- |
| Communication Services with email and managed identity | ACS resource with email service, custom domain, managed identity, and diagnostic logging |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not embed access keys in client applications | Use server-side token issuance with CommunicationIdentityClient to generate scoped user tokens |
| Do not use Azure-managed domains for production email | Configure customer-managed domains with DKIM, SPF, and DMARC verification |

### References

- [Azure Communication Services documentation](https://learn.microsoft.com/azure/communication-services/overview)
- [ACS authentication best practices](https://learn.microsoft.com/azure/communication-services/concepts/authentication)

<hr />

### Checks (5)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-ACS-001](#AZ-ACS-001)</span> | Required | Deploy Azure Communication Services with managed identity and disabled access key authentication |
| <span style="text-wrap:nowrap;">[AZ-ACS-002](#AZ-ACS-002)</span> | Required | Set dataLocation to match compliance requirements for data residency |
| <span style="text-wrap:nowrap;">[AZ-ACS-003](#AZ-ACS-003)</span> | Required | Use user access tokens for client applications — never expose connection strings to clients |
| <span style="text-wrap:nowrap;">[AZ-ACS-004](#AZ-ACS-004)</span> | Recommended | Configure custom domains with DKIM and SPF for email sending |
| <span style="text-wrap:nowrap;">[AZ-ACS-005](#AZ-ACS-005)</span> | Recommended | Enable diagnostic logging for all communication modalities |

<hr />

## AZ-ACS-001
Deploy Azure Communication Services with managed identity and disabled access key authentication

**Severity:** Required  
**Rationale:** Access keys grant full control and cannot be scoped; managed identity with RBAC provides auditable access  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Communication/communicationServices

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Communication/emailServices</span> | <span style="text-wrap:nowrap;">email-service</span> | Email Communication Service for email sending capabilities |
| <span style="text-wrap:nowrap;">Microsoft.Communication/emailServices/domains</span> | <span style="text-wrap:nowrap;">email-domain</span> | Email domain with DKIM, SPF, and DMARC configuration for verified sending |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-acs</span> | Diagnostic settings for chat, SMS, voice, and email operation logs |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Communication Service Contributor</span> | RBAC role assignment for ACS resource management |

<hr />

## AZ-ACS-002
Set dataLocation to match compliance requirements for data residency

**Severity:** Required  
**Rationale:** Communication data (chat transcripts, call recordings) must reside in the correct geography for regulatory compliance  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Communication/communicationServices

<hr />

## AZ-ACS-003
Use user access tokens for client applications — never expose connection strings to clients

**Severity:** Required  
**Rationale:** Connection strings grant full access; user tokens are scoped, short-lived, and tied to identity  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Communication/communicationServices

<hr />

## AZ-ACS-004
Configure custom domains with DKIM and SPF for email sending

**Severity:** Recommended  
**Rationale:** Azure-managed domains have sending limits and cannot be customized; custom domains improve deliverability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Communication/communicationServices

<hr />

## AZ-ACS-005
Enable diagnostic logging for all communication modalities

**Severity:** Recommended  
**Rationale:** Logs enable troubleshooting, usage analytics, and compliance auditing for chat, SMS, voice, and email  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Communication/communicationServices

<hr />
