# Bot Service
Governance policies for Bot Service

**Domain:** `azure-ai`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Bot Service with managed identity and secure Direct Line</td><td>Azure Bot with user-assigned identity, enhanced auth, and trusted origins</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use MSA app passwords for bot authentication</td><td>Use msaAppType=UserAssignedMSI with a user-assigned managed identity</td></tr>
<tr><td>Do not enable Direct Line V1 protocol</td><td>Use V3 with isSecureSiteEnabled=true and configure trustedOrigins</td></tr>
</tbody>
</table>

### References

- [Azure Bot Service security best practices](https://learn.microsoft.com/azure/bot-service/bot-builder-security-guidelines)
- [Bot Direct Line enhanced authentication](https://learn.microsoft.com/azure/bot-service/rest-api/bot-framework-rest-direct-line-3-0-authentication)

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-BOT-001">AZ-BOT-001</a></td><td>Required</td><td>Deploy Azure Bot Service with managed identity and isolated network configuration</td></tr>
<tr><td><a href="#AZ-BOT-002">AZ-BOT-002</a></td><td>Required</td><td>Configure Direct Line channels with enhanced authentication and trusted origins</td></tr>
<tr><td><a href="#AZ-BOT-003">AZ-BOT-003</a></td><td>Recommended</td><td>Enable Application Insights for bot telemetry and conversation analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-BOT-001
Deploy Azure Bot Service with managed identity and isolated network configuration

**Severity:** Required  
**Rationale:** Bot Service handles user conversations; managed identity removes credential management for backend connections  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.BotService/botServices

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.ManagedIdentity/userAssignedIdentities</td><td>id-bot</td><td>User-assigned managed identity for Bot Service MSA authentication</td></tr>
<tr><td>Microsoft.BotService/botServices/channels</td><td>DirectLineChannel</td><td>Direct Line channel with enhanced authentication for secure client communication</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-bot</td><td>Diagnostic settings to route bot activity logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-BOT-002
Configure Direct Line channels with enhanced authentication and trusted origins

**Severity:** Required  
**Rationale:** Enhanced authentication prevents token theft and ensures only trusted origins can embed the bot  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.BotService/botServices

<hr />

## AZ-BOT-003
Enable Application Insights for bot telemetry and conversation analytics

**Severity:** Recommended  
**Rationale:** Bot telemetry provides conversation flow analysis, error tracking, and user engagement metrics  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.BotService/botServices

<hr />
