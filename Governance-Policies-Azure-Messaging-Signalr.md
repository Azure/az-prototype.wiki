# Signalr
Governance policies for Signalr

**Domain:** `azure-messaging`

### Patterns

| Name | Description |
| ---- | ----------- |
| SignalR with private endpoint and Microsoft Entra auth | Secure SignalR deployment with no public access, managed identity, and connectivity logging |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use access key authentication for SignalR | Set disableLocalAuth=true and use managed identity with SignalR App Server role |
| Do not deploy SignalR with public network access | Set publicNetworkAccess to Disabled and use private endpoints |

### References

- [Azure SignalR Service documentation](https://learn.microsoft.com/azure/azure-signalr/signalr-overview)
- [SignalR Service authentication](https://learn.microsoft.com/azure/azure-signalr/signalr-concept-authenticate-oauth)

<hr />

### Checks (3)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-SIG-001](#AZ-SIG-001)</span> | Required | Deploy Azure SignalR Service with managed identity, disabled access keys, and no public access |
| <span style="text-wrap:nowrap;">[AZ-SIG-002](#AZ-SIG-002)</span> | Required | Enable connectivity and messaging logs for connection tracking and troubleshooting |
| <span style="text-wrap:nowrap;">[AZ-SIG-003](#AZ-SIG-003)</span> | Recommended | Configure network ACLs to restrict access by connection type |

<hr />

## AZ-SIG-001
Deploy Azure SignalR Service with managed identity, disabled access keys, and no public access

**Severity:** Required  
**Rationale:** Access keys are shared secrets; managed identity with Microsoft Entra auth provides auditable, per-client access control  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.SignalRService/signalR

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-signalr</span> | Private endpoint for SignalR Service to secure real-time connections |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.service.signalr.net</span> | Private DNS zone for SignalR Service private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-signalr</span> | Diagnostic settings for connectivity and messaging logs to Log Analytics |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">SignalR App Server</span> | RBAC role assignment granting the app server identity the SignalR App Server role (roleDefinitionId: 420fcaa2-552c-430f-98ca-3264be4806c7) |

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
