# Bot Service
Governance policies for Bot Service

**Domain:** `azure-ai`

### Patterns

| Name | Description |
| ---- | ----------- |
| Bot Service with managed identity and secure Direct Line | Azure Bot with user-assigned identity, enhanced auth, and trusted origins |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use MSA app passwords for bot authentication | Use msaAppType=UserAssignedMSI with a user-assigned managed identity |
| Do not enable Direct Line V1 protocol | Use V3 with isSecureSiteEnabled=true and configure trustedOrigins |

### References

- [Azure Bot Service security best practices](https://learn.microsoft.com/azure/bot-service/bot-builder-security-guidelines)
- [Bot Direct Line enhanced authentication](https://learn.microsoft.com/azure/bot-service/rest-api/bot-framework-rest-direct-line-3-0-authentication)

<hr />

### Checks (3)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-BOT-001](#AZ-BOT-001)</span> | Required | Deploy Azure Bot Service with managed identity and isolated network configuration |
| <span style="text-wrap:nowrap;">[AZ-BOT-002](#AZ-BOT-002)</span> | Required | Configure Direct Line channels with enhanced authentication and trusted origins |
| <span style="text-wrap:nowrap;">[AZ-BOT-003](#AZ-BOT-003)</span> | Recommended | Enable Application Insights for bot telemetry and conversation analytics |

<hr />

## AZ-BOT-001
Deploy Azure Bot Service with managed identity and isolated network configuration

**Severity:** Required  
**Rationale:** Bot Service handles user conversations; managed identity removes credential management for backend connections  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.BotService/botServices

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.ManagedIdentity/userAssignedIdentities</span> | <span style="text-wrap:nowrap;">id-bot</span> | User-assigned managed identity for Bot Service MSA authentication |
| <span style="text-wrap:nowrap;">Microsoft.BotService/botServices/channels</span> | <span style="text-wrap:nowrap;">DirectLineChannel</span> | Direct Line channel with enhanced authentication for secure client communication |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-bot</span> | Diagnostic settings to route bot activity logs to Log Analytics |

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
