# DNS Zones
Governance policies for Dns Zones

**Domain:** `azure-networking`

### Patterns

| Name | Description |
| ---- | ----------- |
| Private DNS Zone with VNet link and private endpoint | Private DNS zone for Azure service private endpoints with VNet resolution |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use public DNS for internal service communication | Use Azure Private DNS Zones linked to your VNet |
| Do not use custom DNS zone names for Azure private endpoints | Use the standard privatelink.* zone names documented by Microsoft |

### References

- [Azure DNS documentation](https://learn.microsoft.com/azure/dns/dns-overview)
- [Azure Private DNS documentation](https://learn.microsoft.com/azure/dns/private-dns-overview)
- [Private endpoint DNS configuration](https://learn.microsoft.com/azure/private-link/private-endpoint-dns)

<hr />

### Checks (5)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-DNS-001](#AZ-DNS-001)</span> | Required | Use Azure Private DNS Zones for internal name resolution within virtual networks |
| <span style="text-wrap:nowrap;">[AZ-DNS-002](#AZ-DNS-002)</span> | Required | Link Private DNS Zones to all VNets that need resolution |
| <span style="text-wrap:nowrap;">[AZ-DNS-003](#AZ-DNS-003)</span> | Required | Use standard private DNS zone names for Azure private endpoints |
| <span style="text-wrap:nowrap;">[AZ-DNS-004](#AZ-DNS-004)</span> | Recommended | Configure public DNS zones with appropriate TTL values and DNSSEC when available |
| <span style="text-wrap:nowrap;">[AZ-DNS-005](#AZ-DNS-005)</span> | Recommended | Enable diagnostic settings for DNS zone query logging |

<hr />

## AZ-DNS-001
Use Azure Private DNS Zones for internal name resolution within virtual networks

**Severity:** Required  
**Rationale:** Private DNS zones provide name resolution within VNets without exposing DNS records to the internet  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/dnsZones

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones/virtualNetworkLinks</span> | <span style="text-wrap:nowrap;">link-vnet</span> | VNet link enabling DNS resolution from the virtual network |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints/privateDnsZoneGroups</span> | <span style="text-wrap:nowrap;">default</span> | DNS zone group auto-registering private endpoint A records |

<hr />

## AZ-DNS-002
Link Private DNS Zones to all VNets that need resolution

**Severity:** Required  
**Rationale:** Without VNet links, VMs and services in the VNet cannot resolve private DNS records  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/dnsZones

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">parent-zone</span> | Parent private DNS zone that the VNet link attaches to |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks</span> | <span style="text-wrap:nowrap;">vnet</span> | Target virtual network to link to the private DNS zone |

<hr />

## AZ-DNS-003
Use standard private DNS zone names for Azure private endpoints

**Severity:** Required  
**Rationale:** Azure services expect specific zone names for private endpoint resolution (e.g., privatelink.blob.core.windows.net)  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/dnsZones

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-service</span> | Private endpoint for the Azure service requiring DNS resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones/virtualNetworkLinks</span> | <span style="text-wrap:nowrap;">link-vnet</span> | VNet link enabling private DNS zone resolution from the virtual network |

<hr />

## AZ-DNS-004
Configure public DNS zones with appropriate TTL values and DNSSEC when available

**Severity:** Recommended  
**Rationale:** Low TTL enables faster failover; DNSSEC prevents DNS spoofing for public zones  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/dnsZones

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-dns</span> | Diagnostic settings routing DNS query logs to Log Analytics |

<hr />

## AZ-DNS-005
Enable diagnostic settings for DNS zone query logging

**Severity:** Recommended  
**Rationale:** Query logs help with troubleshooting resolution issues and detecting anomalous patterns  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/dnsZones

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for DNS zone query logs |

<hr />
