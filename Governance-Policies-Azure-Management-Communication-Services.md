# Communication Services
Governance policies for Communication Services

**Domain:** `azure-management`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Communication Services with email and managed identity</td><td>ACS resource with email service, custom domain, managed identity, and diagnostic logging</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not embed access keys in client applications</td><td>Use server-side token issuance with CommunicationIdentityClient to generate scoped user tokens</td></tr>
<tr><td>Do not use Azure-managed domains for production email</td><td>Configure customer-managed domains with DKIM, SPF, and DMARC verification</td></tr>
</tbody>
</table>

### References

- [Azure Communication Services documentation](https://learn.microsoft.com/azure/communication-services/overview)
- [ACS authentication best practices](https://learn.microsoft.com/azure/communication-services/concepts/authentication)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-ACS-001">AZ-ACS-001</a></td><td>Required</td><td>Deploy Azure Communication Services with managed identity and disabled access key authentication</td></tr>
<tr><td><a href="#AZ-ACS-002">AZ-ACS-002</a></td><td>Required</td><td>Set dataLocation to match compliance requirements for data residency</td></tr>
<tr><td><a href="#AZ-ACS-003">AZ-ACS-003</a></td><td>Required</td><td>Use user access tokens for client applications — never expose connection strings to clients</td></tr>
<tr><td><a href="#AZ-ACS-004">AZ-ACS-004</a></td><td>Recommended</td><td>Configure custom domains with DKIM and SPF for email sending</td></tr>
<tr><td><a href="#AZ-ACS-005">AZ-ACS-005</a></td><td>Recommended</td><td>Enable diagnostic logging for all communication modalities</td></tr>
</tbody>
</table>

<hr />

## AZ-ACS-001
Deploy Azure Communication Services with managed identity and disabled access key authentication

**Severity:** Required  
**Rationale:** Access keys grant full control and cannot be scoped; managed identity with RBAC provides auditable access  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Communication/communicationServices

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Communication/emailServices</td><td>email-service</td><td>Email Communication Service for email sending capabilities</td></tr>
<tr><td>Microsoft.Communication/emailServices/domains</td><td>email-domain</td><td>Email domain with DKIM, SPF, and DMARC configuration for verified sending</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-acs</td><td>Diagnostic settings for chat, SMS, voice, and email operation logs</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Communication Service Contributor</td><td>RBAC role assignment for ACS resource management</td></tr>
</tbody>
</table>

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
