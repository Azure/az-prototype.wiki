# Azure Messaging Policies

**2 services, 7 rules**

---

## Notification Hubs

**File**: `notification-hubs.policy.yaml`
**Services**: notification-hubs

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-NH-001 | **[required]** Deploy Notification Hubs namespace with Standard SKU, managed identity, and no public access<br /><br />NEVER: Never hardcode PNS (APNS, FCM, WNS) credentials in IaC — use Key Vault references<br />NEVER: Never use Free tier for production — it lacks SLA, telemetry, and scheduled push<br />NEVER: Never distribute full access SAS keys to client applications — use registration-scoped keys<br />NEVER: Never set publicNetworkAccess to Enabled without IP rules<br />NEVER: Never embed SAS connection strings in mobile application packages | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-NH-002 | **[required]** Store PNS credentials (APNS certificates, FCM keys) in Key Vault and reference from hub configuration | `terraform-agent`, `bicep-agent`, `cloud-architect`, `app-developer` |
| AZ-NH-003 | **[recommended]** Use installation-based registration for device management | `cloud-architect`, `app-developer` |
| AZ-NH-004 | **[recommended]** Enable zone redundancy for high availability | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not embed PNS credentials in IaC templates
  **Instead**: Store APNS certificates, FCM keys, and WNS secrets in Key Vault
- **Don't**: Do not distribute full access SAS keys to clients
  **Instead**: Use listen-only or registration-scoped SAS policies for client applications

<details><summary>References</summary>

- [Azure Notification Hubs documentation](https://learn.microsoft.com/azure/notification-hubs/notification-hubs-push-notification-overview)
- [Notification Hubs security](https://learn.microsoft.com/azure/notification-hubs/notification-hubs-push-notification-security)

</details>

---

## Signalr

**File**: `signalr.policy.yaml`
**Services**: signalr

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-SIG-001 | **[required]** Deploy Azure SignalR Service with managed identity, disabled access keys, and no public access<br /><br />NEVER: Never hardcode SignalR access keys or connection strings in application code<br />NEVER: Never set disableLocalAuth to false — always use Microsoft Entra authentication<br />NEVER: Never set publicNetworkAccess to Enabled without network ACLs<br />NEVER: Never enable LiveTrace in production — it is for debugging only<br />NEVER: Never use Free tier for production — it lacks SLA and private endpoint support<br />NEVER: When disableLocalAuth = true, primaryConnectionString and primaryKey are null in the ARM response. NEVER output or reference them.<br />NEVER: Applications authenticate to SignalR via managed identity using DefaultAzureCredential, NOT connection strings. | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-SIG-002 | **[required]** Enable connectivity and messaging logs for connection tracking and troubleshooting | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-SIG-003 | **[recommended]** Configure network ACLs to restrict access by connection type | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |

### Anti-Patterns

- **Don't**: Do not use access key authentication for SignalR
  **Instead**: Set disableLocalAuth=true and use managed identity with SignalR App Server role
- **Don't**: Do not deploy SignalR with public network access
  **Instead**: Set publicNetworkAccess to Disabled and use private endpoints

<details><summary>References</summary>

- [Azure SignalR Service documentation](https://learn.microsoft.com/azure/azure-signalr/signalr-overview)
- [SignalR Service authentication](https://learn.microsoft.com/azure/azure-signalr/signalr-concept-authenticate-oauth)

</details>

---
