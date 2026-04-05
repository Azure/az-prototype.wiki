# Networking
Governance policies for Networking Optimization

**Domain:** `performance`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Edge-optimized content delivery</td><td>Front Door/CDN for static content + API routing, with separate origin groups for static (Storage) and dynamic (App Service) content</td></tr>
<tr><td>Multi-region active-active</td><td>Traffic Manager Performance routing with health probes for automatic failover to closest healthy region</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not serve static content from application servers</td><td>Host static content in Storage Account and serve through Front Door/CDN with edge caching</td></tr>
<tr><td>Do not deploy production applications in a single region</td><td>Use multi-region deployment with Traffic Manager or Front Door for latency and availability</td></tr>
<tr><td>Do not use VPN Gateway for latency-sensitive production workloads</td><td>Use ExpressRoute for predictable, low-latency private connectivity</td></tr>
<tr><td>Do not skip accelerated networking for production VMs</td><td>Enable enableAcceleratedNetworking on all D/E/F/M-series VM NICs</td></tr>
</tbody>
</table>

### References

- [Azure Front Door routing](https://learn.microsoft.com/azure/frontdoor/front-door-routing-architecture)
- [Traffic Manager routing methods](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-routing-methods)
- [Accelerated Networking](https://learn.microsoft.com/azure/virtual-network/accelerated-networking-overview)
- [ExpressRoute overview](https://learn.microsoft.com/azure/expressroute/expressroute-introduction)
- [Multi-region web application](https://learn.microsoft.com/azure/architecture/reference-architectures/app-service-web-app/multi-region)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-PERF-NET-001">WAF-PERF-NET-001</a></td><td>Required</td><td>Serve static content through CDN or Front Door — configure origin groups, caching, and compression for optimal delivery</td></tr>
<tr><td><a href="#WAF-PERF-NET-002">WAF-PERF-NET-002</a></td><td>Recommended</td><td>Configure connection keep-alive and HTTP/2 for App Service and API Management to reduce connection overhead</td></tr>
<tr><td><a href="#WAF-PERF-NET-003">WAF-PERF-NET-003</a></td><td>Recommended</td><td>Configure multi-region deployment with Traffic Manager or Front Door for latency-sensitive production workloads</td></tr>
<tr><td><a href="#WAF-PERF-NET-004">WAF-PERF-NET-004</a></td><td>Recommended</td><td>Enable accelerated networking for production VMs and VMSS to reduce latency and increase throughput</td></tr>
<tr><td><a href="#WAF-PERF-NET-005">WAF-PERF-NET-005</a></td><td>Recommended</td><td>Select ExpressRoute over VPN Gateway for production workloads requiring predictable latency, high throughput, or private network connectivity</td></tr>
</tbody>
</table>

<hr />

## WAF-PERF-NET-001
Serve static content through CDN or Front Door — configure origin groups, caching, and compression for optimal delivery

**Severity:** Required  
**Rationale:** Serving static content from origin adds 50-200ms latency per request; CDN/Front Door reduces this to <10ms from edge POPs globally  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Network/frontDoors
- Microsoft.Cdn/profiles
- Microsoft.Web/sites
- Microsoft.ApiManagement/service
- Microsoft.Network/trafficManagerProfiles
- Microsoft.Compute/virtualMachines
- Microsoft.Network/loadBalancers
- Microsoft.Network/virtualNetworks
- Microsoft.Network/virtualNetworkGateways
- Microsoft.Network/expressRouteCircuits

<hr />

## WAF-PERF-NET-002
Configure connection keep-alive and HTTP/2 for App Service and API Management to reduce connection overhead

**Severity:** Recommended  
**Rationale:** Each new TCP+TLS connection adds 50-150ms overhead; keep-alive reuses connections and HTTP/2 multiplexes requests on a single connection  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Network/frontDoors
- Microsoft.Cdn/profiles
- Microsoft.Web/sites
- Microsoft.ApiManagement/service
- Microsoft.Network/trafficManagerProfiles
- Microsoft.Compute/virtualMachines
- Microsoft.Network/loadBalancers
- Microsoft.Network/virtualNetworks
- Microsoft.Network/virtualNetworkGateways
- Microsoft.Network/expressRouteCircuits

<hr />

## WAF-PERF-NET-003
Configure multi-region deployment with Traffic Manager or Front Door for latency-sensitive production workloads

**Severity:** Recommended  
**Rationale:** Single-region deployment adds 50-300ms latency for users in distant regions; multi-region deployment ensures <50ms latency globally  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/frontDoors
- Microsoft.Cdn/profiles
- Microsoft.Web/sites
- Microsoft.ApiManagement/service
- Microsoft.Network/trafficManagerProfiles
- Microsoft.Compute/virtualMachines
- Microsoft.Network/loadBalancers
- Microsoft.Network/virtualNetworks
- Microsoft.Network/virtualNetworkGateways
- Microsoft.Network/expressRouteCircuits

<hr />

## WAF-PERF-NET-004
Enable accelerated networking for production VMs and VMSS to reduce latency and increase throughput

**Severity:** Recommended  
**Rationale:** Accelerated networking bypasses the host virtual switch, reducing latency by 50% and increasing throughput by 2-5x. Available on D/E/F/M-series VMs  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/frontDoors
- Microsoft.Cdn/profiles
- Microsoft.Web/sites
- Microsoft.ApiManagement/service
- Microsoft.Network/trafficManagerProfiles
- Microsoft.Compute/virtualMachines
- Microsoft.Network/loadBalancers
- Microsoft.Network/virtualNetworks
- Microsoft.Network/virtualNetworkGateways
- Microsoft.Network/expressRouteCircuits

<hr />

## WAF-PERF-NET-005
Select ExpressRoute over VPN Gateway for production workloads requiring predictable latency, high throughput, or private network connectivity

**Severity:** Recommended  
**Rationale:** VPN Gateway traffic traverses the public internet with variable latency; ExpressRoute provides dedicated private connectivity with guaranteed bandwidth and SLA  
**Agents:** `cloud-architect, cost-analyst, terraform-agent, bicep-agent`

### Targets

- Microsoft.Network/frontDoors
- Microsoft.Cdn/profiles
- Microsoft.Web/sites
- Microsoft.ApiManagement/service
- Microsoft.Network/trafficManagerProfiles
- Microsoft.Compute/virtualMachines
- Microsoft.Network/loadBalancers
- Microsoft.Network/virtualNetworks
- Microsoft.Network/virtualNetworkGateways
- Microsoft.Network/expressRouteCircuits

<hr />
