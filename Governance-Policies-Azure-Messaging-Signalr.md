# Signalr
Governance policies for Signalr

**Domain:** `azure-messaging`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>SignalR with private endpoint and Microsoft Entra auth</td><td>Secure SignalR deployment with no public access, managed identity, and connectivity logging</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use access key authentication for SignalR</td><td>Set disableLocalAuth=true and use managed identity with SignalR App Server role</td></tr>
<tr><td>Do not deploy SignalR with public network access</td><td>Set publicNetworkAccess to Disabled and use private endpoints</td></tr>
</tbody>
</table>

### References

- [Azure SignalR Service documentation](https://learn.microsoft.com/azure/azure-signalr/signalr-overview)
- [SignalR Service authentication](https://learn.microsoft.com/azure/azure-signalr/signalr-concept-authenticate-oauth)

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-SIG-001">AZ-SIG-001</a></td><td>Required</td><td>Deploy Azure SignalR Service with managed identity, disabled access keys, and no public access</td></tr>
<tr><td><a href="#AZ-SIG-002">AZ-SIG-002</a></td><td>Required</td><td>Enable connectivity and messaging logs for connection tracking and troubleshooting</td></tr>
<tr><td><a href="#AZ-SIG-003">AZ-SIG-003</a></td><td>Recommended</td><td>Configure network ACLs to restrict access by connection type</td></tr>
</tbody>
</table>

<hr />

## AZ-SIG-001
Deploy Azure SignalR Service with managed identity, disabled access keys, and no public access

**Severity:** Required  
**Rationale:** Access keys are shared secrets; managed identity with Microsoft Entra auth provides auditable, per-client access control  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.SignalRService/signalR

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-signalr</td><td>Private endpoint for SignalR Service to secure real-time connections</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.service.signalr.net</td><td>Private DNS zone for SignalR Service private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-signalr</td><td>Diagnostic settings for connectivity and messaging logs to Log Analytics</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>SignalR App Server</td><td>RBAC role assignment granting the app server identity the SignalR App Server role (roleDefinitionId: 420fcaa2-552c-430f-98ca-3264be4806c7)</td></tr>
</tbody>
</table>

<hr />

## AZ-SIG-002
Enable connectivity and messaging logs for connection tracking and troubleshooting

**Severity:** Required  
**Rationale:** Without logs, connection failures and message delivery issues cannot be diagnosed  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.SignalRService/signalR

<hr />

## AZ-SIG-003
Configure network ACLs to restrict access by connection type

**Severity:** Recommended  
**Rationale:** Network ACLs provide fine-grained control over which connection types are allowed through which endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.SignalRService/signalR

<hr />
