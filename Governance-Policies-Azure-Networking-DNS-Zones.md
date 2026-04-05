# DNS Zones
Governance policies for Dns Zones

**Domain:** `azure-networking`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Private DNS Zone with VNet link and private endpoint</td><td>Private DNS zone for Azure service private endpoints with VNet resolution</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use public DNS for internal service communication</td><td>Use Azure Private DNS Zones linked to your VNet</td></tr>
<tr><td>Do not use custom DNS zone names for Azure private endpoints</td><td>Use the standard privatelink.* zone names documented by Microsoft</td></tr>
</tbody>
</table>

### References

- [Azure DNS documentation](https://learn.microsoft.com/azure/dns/dns-overview)
- [Azure Private DNS documentation](https://learn.microsoft.com/azure/dns/private-dns-overview)
- [Private endpoint DNS configuration](https://learn.microsoft.com/azure/private-link/private-endpoint-dns)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-DNS-001">AZ-DNS-001</a></td><td>Required</td><td>Use Azure Private DNS Zones for internal name resolution within virtual networks</td></tr>
<tr><td><a href="#AZ-DNS-002">AZ-DNS-002</a></td><td>Required</td><td>Link Private DNS Zones to all VNets that need resolution</td></tr>
<tr><td><a href="#AZ-DNS-003">AZ-DNS-003</a></td><td>Required</td><td>Use standard private DNS zone names for Azure private endpoints</td></tr>
<tr><td><a href="#AZ-DNS-004">AZ-DNS-004</a></td><td>Recommended</td><td>Configure public DNS zones with appropriate TTL values and DNSSEC when available</td></tr>
<tr><td><a href="#AZ-DNS-005">AZ-DNS-005</a></td><td>Recommended</td><td>Enable diagnostic settings for DNS zone query logging</td></tr>
</tbody>
</table>

<hr />

## AZ-DNS-001
Use Azure Private DNS Zones for internal name resolution within virtual networks

**Severity:** Required  
**Rationale:** Private DNS zones provide name resolution within VNets without exposing DNS records to the internet  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/dnsZones

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateDnsZones/virtualNetworkLinks</td><td>link-vnet</td><td>VNet link enabling DNS resolution from the virtual network</td></tr>
<tr><td>Microsoft.Network/privateEndpoints/privateDnsZoneGroups</td><td>default</td><td>DNS zone group auto-registering private endpoint A records</td></tr>
</tbody>
</table>

<hr />

## AZ-DNS-002
Link Private DNS Zones to all VNets that need resolution

**Severity:** Required  
**Rationale:** Without VNet links, VMs and services in the VNet cannot resolve private DNS records  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/dnsZones

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateDnsZones</td><td>parent-zone</td><td>Parent private DNS zone that the VNet link attaches to</td></tr>
<tr><td>Microsoft.Network/virtualNetworks</td><td>vnet</td><td>Target virtual network to link to the private DNS zone</td></tr>
</tbody>
</table>

<hr />

## AZ-DNS-003
Use standard private DNS zone names for Azure private endpoints

**Severity:** Required  
**Rationale:** Azure services expect specific zone names for private endpoint resolution (e.g., privatelink.blob.core.windows.net)  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/dnsZones

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-service</td><td>Private endpoint for the Azure service requiring DNS resolution</td></tr>
<tr><td>Microsoft.Network/privateDnsZones/virtualNetworkLinks</td><td>link-vnet</td><td>VNet link enabling private DNS zone resolution from the virtual network</td></tr>
</tbody>
</table>

<hr />

## AZ-DNS-004
Configure public DNS zones with appropriate TTL values and DNSSEC when available

**Severity:** Recommended  
**Rationale:** Low TTL enables faster failover; DNSSEC prevents DNS spoofing for public zones  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/dnsZones

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-dns</td><td>Diagnostic settings routing DNS query logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-DNS-005
Enable diagnostic settings for DNS zone query logging

**Severity:** Recommended  
**Rationale:** Query logs help with troubleshooting resolution issues and detecting anomalous patterns  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Network/dnsZones

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for DNS zone query logs</td></tr>
</tbody>
</table>

<hr />
