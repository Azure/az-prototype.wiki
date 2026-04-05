# Notification Hubs
Governance policies for Notification Hubs

**Domain:** `azure-messaging`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Notification Hubs with private endpoint and zone redundancy</td><td>Standard tier namespace with zone redundancy, private endpoints, and Key Vault-backed PNS credentials</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not embed PNS credentials in IaC templates</td><td>Store APNS certificates, FCM keys, and WNS secrets in Key Vault</td></tr>
<tr><td>Do not distribute full access SAS keys to clients</td><td>Use listen-only or registration-scoped SAS policies for client applications</td></tr>
</tbody>
</table>

### References

- [Azure Notification Hubs documentation](https://learn.microsoft.com/azure/notification-hubs/notification-hubs-push-notification-overview)
- [Notification Hubs security](https://learn.microsoft.com/azure/notification-hubs/notification-hubs-push-notification-security)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-NH-001">AZ-NH-001</a></td><td>Required</td><td>Deploy Notification Hubs namespace with Standard SKU, managed identity, and no public access</td></tr>
<tr><td><a href="#AZ-NH-002">AZ-NH-002</a></td><td>Required</td><td>Store PNS credentials (APNS certificates, FCM keys) in Key Vault and reference from hub configuration</td></tr>
<tr><td><a href="#AZ-NH-003">AZ-NH-003</a></td><td>Recommended</td><td>Use installation-based registration for device management</td></tr>
<tr><td><a href="#AZ-NH-004">AZ-NH-004</a></td><td>Recommended</td><td>Enable zone redundancy for high availability</td></tr>
</tbody>
</table>

<hr />

## AZ-NH-001
Deploy Notification Hubs namespace with Standard SKU, managed identity, and no public access

**Severity:** Required  
**Rationale:** Standard SKU provides SLA, telemetry, and scheduled push; managed identity eliminates SAS key management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.NotificationHubs/namespaces

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.NotificationHubs/namespaces/notificationHubs</td><td>notification-hub</td><td>Notification Hub within the namespace for platform notification service (PNS) integration</td></tr>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-nh</td><td>Private endpoint for Notification Hubs namespace</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.servicebus.windows.net</td><td>Private DNS zone for Notification Hubs private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-nh</td><td>Diagnostic settings for push notification delivery logs</td></tr>
</tbody>
</table>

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
