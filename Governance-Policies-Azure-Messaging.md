# Azure Messaging Policies

**2 services, 7 rules**

---

## Notification Hubs

**File**: `notification-hubs.policy.yaml`
**Services**: notification-hubs

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| NH-001 | required | Deploy Notification Hubs namespace with Standard SKU, managed identity, and no public access |
| NH-002 | required | Store PNS credentials (APNS certificates, FCM keys) in Key Vault and reference from hub configuration |
| NH-003 | recommended | Use installation-based registration for device management |
| NH-004 | recommended | Enable zone redundancy for high availability |

**NH-001 Prohibitions:**
- Never hardcode PNS (APNS, FCM, WNS) credentials in IaC — use Key Vault references
- Never use Free tier for production — it lacks SLA, telemetry, and scheduled push
- Never distribute full access SAS keys to client applications — use registration-scoped keys
- Never set publicNetworkAccess to Enabled without IP rules
- Never embed SAS connection strings in mobile application packages

### Anti-Patterns

- **Don't**: Do not embed PNS credentials in IaC templates
  **Instead**: Store APNS certificates, FCM keys, and WNS secrets in Key Vault
- **Don't**: Do not distribute full access SAS keys to clients
  **Instead**: Use listen-only or registration-scoped SAS policies for client applications

### References

- [Azure Notification Hubs documentation](https://learn.microsoft.com/azure/notification-hubs/notification-hubs-push-notification-overview)
- [Notification Hubs security](https://learn.microsoft.com/azure/notification-hubs/notification-hubs-push-notification-security)

---

## Signalr

**File**: `signalr.policy.yaml`
**Services**: signalr

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| SIG-001 | required | Deploy Azure SignalR Service with managed identity, disabled access keys, and no public access |
| SIG-002 | required | Enable connectivity and messaging logs for connection tracking and troubleshooting |
| SIG-003 | recommended | Configure network ACLs to restrict access by connection type |

**SIG-001 Prohibitions:**
- Never hardcode SignalR access keys or connection strings in application code
- Never set disableLocalAuth to false — always use Microsoft Entra authentication
- Never set publicNetworkAccess to Enabled without network ACLs
- Never enable LiveTrace in production — it is for debugging only
- Never use Free tier for production — it lacks SLA and private endpoint support
- When disableLocalAuth = true, primaryConnectionString and primaryKey are null in the ARM response. NEVER output or reference them.
- Applications authenticate to SignalR via managed identity using DefaultAzureCredential, NOT connection strings.

### Anti-Patterns

- **Don't**: Do not use access key authentication for SignalR
  **Instead**: Set disableLocalAuth=true and use managed identity with SignalR App Server role
- **Don't**: Do not deploy SignalR with public network access
  **Instead**: Set publicNetworkAccess to Disabled and use private endpoints

### References

- [Azure SignalR Service documentation](https://learn.microsoft.com/azure/azure-signalr/signalr-overview)
- [SignalR Service authentication](https://learn.microsoft.com/azure/azure-signalr/signalr-concept-authenticate-oauth)

---
