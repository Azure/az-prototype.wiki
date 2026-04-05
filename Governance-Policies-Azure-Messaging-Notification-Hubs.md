# Notification Hubs
Governance policies for Notification Hubs

**Domain:** `azure-messaging`

### Patterns

| Name | Description |
| ---- | ----------- |
| Notification Hubs with private endpoint and zone redundancy | Standard tier namespace with zone redundancy, private endpoints, and Key Vault-backed PNS credentials |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not embed PNS credentials in IaC templates | Store APNS certificates, FCM keys, and WNS secrets in Key Vault |
| Do not distribute full access SAS keys to clients | Use listen-only or registration-scoped SAS policies for client applications |

### References

- [Azure Notification Hubs documentation](https://learn.microsoft.com/azure/notification-hubs/notification-hubs-push-notification-overview)
- [Notification Hubs security](https://learn.microsoft.com/azure/notification-hubs/notification-hubs-push-notification-security)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-NH-001](#AZ-NH-001)</span> | Required | Deploy Notification Hubs namespace with Standard SKU, managed identity, and no public access |
| <span style="text-wrap:nowrap;">[AZ-NH-002](#AZ-NH-002)</span> | Required | Store PNS credentials (APNS certificates, FCM keys) in Key Vault and reference from hub configuration |
| <span style="text-wrap:nowrap;">[AZ-NH-003](#AZ-NH-003)</span> | Recommended | Use installation-based registration for device management |
| <span style="text-wrap:nowrap;">[AZ-NH-004](#AZ-NH-004)</span> | Recommended | Enable zone redundancy for high availability |

<hr />

## AZ-NH-001
Deploy Notification Hubs namespace with Standard SKU, managed identity, and no public access

**Severity:** Required  
**Rationale:** Standard SKU provides SLA, telemetry, and scheduled push; managed identity eliminates SAS key management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.NotificationHubs/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.NotificationHubs/namespaces/notificationHubs</span> | <span style="text-wrap:nowrap;">notification-hub</span> | Notification Hub within the namespace for platform notification service (PNS) integration |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-nh</span> | Private endpoint for Notification Hubs namespace |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.servicebus.windows.net</span> | Private DNS zone for Notification Hubs private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-nh</span> | Diagnostic settings for push notification delivery logs |

<hr />

## AZ-NH-002
Store PNS credentials (APNS certificates, FCM keys) in Key Vault and reference from hub configuration

**Severity:** Required  
**Rationale:** PNS credentials are sensitive and must be rotated; Key Vault provides audited access and rotation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.NotificationHubs/namespaces

<hr />

## AZ-NH-003
Use installation-based registration for device management

**Severity:** Recommended  
**Rationale:** Installations provide a newer API, support multiple PNS handles per device, and enable partial updates  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.NotificationHubs/namespaces

<hr />

## AZ-NH-004
Enable zone redundancy for high availability

**Severity:** Recommended  
**Rationale:** Zone redundancy ensures notification delivery during availability zone failures  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.NotificationHubs/namespaces

<hr />
