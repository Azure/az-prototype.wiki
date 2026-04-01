# Azure Networking Policies

**17 services, 79 rules**

---

## Application Gateway

**File**: `application-gateway.policy.yaml`
**Services**: application-gateway

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-AGW-001 | **[required]** Deploy Application Gateway v2 with WAF_v2 SKU for web application protection<br /><br />NEVER: Do not use v1 SKU — it lacks autoscaling, zone redundancy, and advanced WAF<br />NEVER: Do not use Standard_v2 without WAF unless WAF is handled upstream by a CDN/Front Door<br />NEVER: Do not deploy without zone redundancy in production | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-AGW-002 | **[required]** Configure WAF policy in Prevention mode with OWASP 3.2 ruleset<br /><br />NEVER: Do not use Detection mode in production — it only logs and does not block attacks<br />NEVER: Do not disable requestBodyCheck — it leaves the application vulnerable to body-based attacks<br />NEVER: Do not use OWASP 2.x rulesets — they are outdated | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-AGW-003 | **[required]** Enforce TLS 1.2+ with strong SSL policy for all HTTPS listeners<br /><br />NEVER: Do not use AppGwSslPolicy20150501 or older policies — they allow TLS 1.0/1.1<br />NEVER: Do not use self-signed certificates in production<br />NEVER: Do not hardcode SSL certificate passwords in templates | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-AGW-004 | **[recommended]** Enable diagnostic settings for access logs, performance logs, and WAF logs<br /><br />NEVER: Do not omit ApplicationGatewayFirewallLog when WAF is enabled | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-AGW-005 | **[recommended]** Configure autoscaling with appropriate minimum and maximum instance counts | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| AZ-AGW-006 | **[recommended]** Integrate Application Gateway with Key Vault for SSL/TLS certificate management | `cloud-architect`, `terraform-agent`, `bicep-agent`, `security-reviewer` |
| AZ-AGW-007 | **[recommended]** Configure connection draining on backend HTTP settings | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| AZ-AGW-008 | **[recommended]** Use HTTPS backend health probes with valid certificates<br /><br />NEVER: Do not use HTTP probes for backends that support HTTPS | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not deploy Application Gateway v1
  **Instead**: Use v2 SKU with WAF for autoscaling, zone redundancy, and web protection
- **Don't**: Do not run WAF in Detection mode for production
  **Instead**: Use Prevention mode to actively block malicious requests

<details><summary>References</summary>

- [Application Gateway documentation](https://learn.microsoft.com/azure/application-gateway/overview)
- [WAF on Application Gateway](https://learn.microsoft.com/azure/web-application-firewall/ag/ag-overview)
- [WAF: Application Gateway service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-application-gateway)
- [Application Gateway autoscaling](https://learn.microsoft.com/azure/application-gateway/application-gateway-autoscaling-zone-redundant)
- [Application Gateway Key Vault integration](https://learn.microsoft.com/azure/application-gateway/key-vault-certs)

</details>

---

## Bastion

**File**: `bastion.policy.yaml`
**Services**: bastion

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-BAS-001 | **[required]** Deploy Azure Bastion with Standard SKU for production workloads<br /><br />NEVER: Do not use Basic SKU for production — it lacks tunneling, file copy, and native client support<br />NEVER: Do not enable shareable links unless explicitly required — they bypass Azure AD conditional access<br />NEVER: Do not deploy Bastion in a subnet other than AzureBastionSubnet<br />NEVER: Do not use a subnet smaller than /26 for AzureBastionSubnet | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-BAS-002 | **[required]** Create a dedicated AzureBastionSubnet with minimum /26 prefix and required NSG<br /><br />NEVER: Do not name the subnet anything other than AzureBastionSubnet<br />NEVER: Do not omit NSG from AzureBastionSubnet | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-BAS-003 | **[required]** Configure NSG on AzureBastionSubnet with mandatory inbound and outbound rules<br /><br />NEVER: Do not omit mandatory GatewayManager inbound rule — Bastion will fail health checks<br />NEVER: Do not allow RDP/SSH inbound from Internet — only Bastion should broker these connections | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-BAS-004 | **[recommended]** Enable diagnostic settings for Bastion audit and session logs<br /><br />NEVER: Do not skip BastionAuditLogs — they are essential for session tracking and compliance | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not expose VM RDP/SSH ports directly to the internet
  **Instead**: Use Azure Bastion as a managed jump host for all remote access
- **Don't**: Do not deploy Bastion without an NSG on AzureBastionSubnet
  **Instead**: Apply NSG with mandatory Bastion rules per Microsoft documentation

<details><summary>References</summary>

- [Azure Bastion documentation](https://learn.microsoft.com/azure/bastion/bastion-overview)
- [NSG rules for Azure Bastion](https://learn.microsoft.com/azure/bastion/bastion-nsg)

</details>

---

## Cdn

**File**: `cdn.policy.yaml`
**Services**: cdn

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-CDN-001 | **[required]** Deploy Azure CDN Standard profile with HTTPS enforcement and optimized caching<br /><br />NEVER: Never set isHttpAllowed to true without an HTTPS redirect rule<br />NEVER: Never serve content over HTTP without redirecting to HTTPS<br />NEVER: Never use wildcard custom domains without explicit security review<br />NEVER: Never cache authenticated or personalized content — use cache-control headers<br />NEVER: Never expose origin server directly — always serve through CDN endpoint | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-CDN-002 | **[required]** Enforce HTTPS-only delivery with HTTP-to-HTTPS redirect | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-CDN-003 | **[recommended]** Enable compression for text-based content types | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-CDN-004 | **[recommended]** Configure custom domain with managed HTTPS certificate | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-CDN-005 | **[recommended]** Set appropriate cache TTLs and query string caching behavior | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not allow HTTP content delivery
  **Instead**: Set isHttpAllowed to false or configure HTTP-to-HTTPS redirect rule
- **Don't**: Do not cache authenticated or user-specific content
  **Instead**: Use appropriate Cache-Control headers and bypass caching for authenticated requests

<details><summary>References</summary>

- [Azure CDN documentation](https://learn.microsoft.com/azure/cdn/cdn-overview)
- [CDN caching rules](https://learn.microsoft.com/azure/cdn/cdn-caching-rules)

</details>

---

## Ddos Protection

**File**: `ddos-protection.policy.yaml`
**Services**: ddos-protection

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-DDOS-001 | **[required]** Deploy DDoS Protection Plan and associate with all VNets containing public-facing resources<br /><br />NEVER: Never deploy public-facing VNets without DDoS Protection Plan association<br />NEVER: Never set enableDdosProtection to false on VNets with public IP addresses<br />NEVER: Never skip DDoS attack metric alerts — immediate notification is critical | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-DDOS-002 | **[required]** Configure DDoS attack metric alerts on all public IP addresses | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-DDOS-003 | **[recommended]** Enable DDoS diagnostic logging for attack analytics and post-incident review | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not deploy public-facing services without DDoS Protection
  **Instead**: Create a DDoS Protection Plan and associate with all VNets containing public IPs
- **Don't**: Do not skip attack notification alerts
  **Instead**: Configure metric alerts on IfUnderDDoSAttack for all public IP addresses

<details><summary>References</summary>

- [Azure DDoS Protection overview](https://learn.microsoft.com/azure/ddos-protection/ddos-protection-overview)
- [Configure DDoS diagnostic logging](https://learn.microsoft.com/azure/ddos-protection/diagnostic-logging)

</details>

---

## Dns Zones

**File**: `dns-zones.policy.yaml`
**Services**: dns-zones

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-DNS-001 | **[required]** Use Azure Private DNS Zones for internal name resolution within virtual networks<br /><br />NEVER: Do not use public DNS zones for internal service discovery<br />NEVER: Do not create private DNS zones without VNet links — they will not resolve | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-DNS-002 | **[required]** Link Private DNS Zones to all VNets that need resolution<br /><br />NEVER: Do not enable registrationEnabled unless auto-registration of VM records is explicitly needed<br />NEVER: Do not create multiple VNet links to the same VNet for the same zone | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-DNS-003 | **[required]** Use standard private DNS zone names for Azure private endpoints<br /><br />NEVER: Do not use custom zone names for private endpoints — Azure expects standard privatelink.* names<br />NEVER: Do not create duplicate private DNS zones for the same service in the same resource group | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-DNS-004 | **[recommended]** Configure public DNS zones with appropriate TTL values and DNSSEC when available<br /><br />NEVER: Do not set TTL to 0 — it disables caching and increases query load<br />NEVER: Do not create wildcard records unless explicitly required | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-DNS-005 | **[recommended]** Enable diagnostic settings for DNS zone query logging<br /><br />NEVER: Do not skip DNS diagnostics in production — resolution failures are hard to debug without logs | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use public DNS for internal service communication
  **Instead**: Use Azure Private DNS Zones linked to your VNet
- **Don't**: Do not use custom DNS zone names for Azure private endpoints
  **Instead**: Use the standard privatelink.* zone names documented by Microsoft

<details><summary>References</summary>

- [Azure DNS documentation](https://learn.microsoft.com/azure/dns/dns-overview)
- [Azure Private DNS documentation](https://learn.microsoft.com/azure/dns/private-dns-overview)
- [Private endpoint DNS configuration](https://learn.microsoft.com/azure/private-link/private-endpoint-dns)

</details>

---

## Expressroute

**File**: `expressroute.policy.yaml`
**Services**: expressroute

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-ER-001 | **[required]** Deploy ExpressRoute circuit with Premium tier for cross-region connectivity or large route tables<br /><br />NEVER: Do not enable allowClassicOperations — classic deployment model is deprecated<br />NEVER: Do not use Standard tier if connecting across geopolitical regions<br />NEVER: Do not share circuit service keys — treat them as secrets | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ER-002 | **[required]** Deploy ExpressRoute Gateway with ErGw2AZ or higher SKU for zone redundancy<br /><br />NEVER: Do not use non-AZ SKUs for production ExpressRoute gateways<br />NEVER: Do not colocate VPN and ExpressRoute gateways in the same GatewaySubnet without planning | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ER-003 | **[required]** Configure private peering with BFD enabled for fast failover<br /><br />NEVER: Do not use Microsoft peering for internal traffic — use private peering<br />NEVER: Do not use overlapping address prefixes between primary and secondary paths | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-ER-004 | **[recommended]** Enable diagnostic settings for ExpressRoute circuit and gateway<br /><br />NEVER: Do not omit PeeringRouteLog — it tracks BGP route changes | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use ExpressRoute without a redundant circuit or VPN failover
  **Instead**: Configure a secondary ExpressRoute circuit or S2S VPN as backup
- **Don't**: Do not expose ExpressRoute service keys in source control
  **Instead**: Store service keys in Key Vault and reference via secure parameters

<details><summary>References</summary>

- [ExpressRoute documentation](https://learn.microsoft.com/azure/expressroute/expressroute-introduction)
- [ExpressRoute high availability](https://learn.microsoft.com/azure/expressroute/designing-for-high-availability-with-expressroute)

</details>

---

## Firewall

**File**: `firewall.policy.yaml`
**Services**: azure-firewall

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-FW-001 | **[required]** Deploy Azure Firewall Premium with threat intelligence, IDPS, and TLS inspection<br /><br />NEVER: Never deploy Azure Firewall without a firewall policy — always use policy-based management<br />NEVER: Never set threatIntelMode to Off — use Alert or Deny<br />NEVER: Never deploy without zone redundancy (zones 1, 2, 3)<br />NEVER: Never use Basic SKU public IP — use Standard SKU<br />NEVER: Never use the AzureFirewallSubnet for any resources other than Azure Firewall<br />NEVER: Never hardcode Key Vault secret IDs for TLS certificates | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-FW-002 | **[required]** Deploy in zone-redundant configuration across all three availability zones | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-FW-003 | **[required]** Enable DNS proxy on the firewall policy for FQDN-based network rules | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-FW-004 | **[recommended]** Organize rules into rule collection groups by function (infra, app, network) | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-FW-005 | **[recommended]** Use structured firewall log format and send to Log Analytics<br /><br />NEVER: Do not enable both structured and legacy diagnostic log formats simultaneously | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-FW-006 | **[recommended]** Monitor SNAT port utilization, firewall health state, throughput, and latency probe metrics | `cloud-architect`, `monitoring-agent` |
| AZ-FW-007 | **[recommended]** Configure at least 5 public IP addresses for deployments susceptible to SNAT port exhaustion | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| AZ-FW-008 | **[recommended]** Use policy analytics dashboard to identify and optimize firewall policies | `cloud-architect`, `security-reviewer` |
| AZ-FW-009 | **[recommended]** Place frequently used rules early in rule collection groups to optimize latency | `cloud-architect`, `terraform-agent`, `bicep-agent` |

### Anti-Patterns

- **Don't**: Do not deploy firewall without a dedicated firewall policy
  **Instead**: Always create a firewallPolicy resource and reference it from the firewall
- **Don't**: Do not set threat intelligence to Off
  **Instead**: Set threatIntelMode to Deny for maximum protection

<details><summary>References</summary>

- [Azure Firewall documentation](https://learn.microsoft.com/azure/firewall/overview)
- [Azure Firewall Premium features](https://learn.microsoft.com/azure/firewall/premium-features)
- [WAF: Azure Firewall service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-firewall)
- [Azure Firewall monitoring](https://learn.microsoft.com/azure/firewall/monitor-firewall)
- [Azure Firewall policy analytics](https://learn.microsoft.com/azure/firewall/policy-analytics)

</details>

---

## Load Balancer

**File**: `load-balancer.policy.yaml`
**Services**: load-balancer

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-LB-001 | **[required]** Deploy Load Balancer with Standard SKU — Basic SKU is being retired<br /><br />NEVER: Do not use Basic SKU — it is being retired and lacks SLA<br />NEVER: Do not mix Basic and Standard SKU resources in the same backend pool<br />NEVER: Do not leave disableOutboundSnat as false unless you explicitly need implicit SNAT<br />NEVER: Do not use HTTP probes for health checks unless the backend requires it — prefer Tcp or Https | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-LB-002 | **[required]** Enable TCP reset on idle timeout for all load balancing rules<br /><br />NEVER: Do not set enableTcpReset to false — half-open connections degrade reliability | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-LB-003 | **[recommended]** Use explicit outbound rules instead of implicit SNAT for outbound connectivity<br /><br />NEVER: Do not rely on implicit SNAT for production workloads | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-LB-004 | **[recommended]** Enable diagnostic settings for Load Balancer health probe and SNAT metrics<br /><br />NEVER: Do not omit health probe status logs — they are critical for diagnosing backend issues | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use Basic Load Balancer for new deployments
  **Instead**: Always use Standard SKU — Basic is being retired
- **Don't**: Do not rely on implicit SNAT for production outbound connectivity
  **Instead**: Use explicit outbound rules or NAT Gateway for deterministic SNAT

<details><summary>References</summary>

- [Azure Load Balancer documentation](https://learn.microsoft.com/azure/load-balancer/load-balancer-overview)
- [Standard Load Balancer and outbound connections](https://learn.microsoft.com/azure/load-balancer/load-balancer-outbound-connections)

</details>

---

## Nat Gateway

**File**: `nat-gateway.policy.yaml`
**Services**: nat-gateway

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-NAT-001 | **[required]** Use Standard SKU for NAT Gateway with zone-redundant public IP<br /><br />NEVER: Do not use Basic SKU public IPs — NAT Gateway requires Standard SKU<br />NEVER: Do not set idleTimeoutInMinutes above 120 — causes connection tracking overhead<br />NEVER: Do not associate NAT Gateway with subnets that already have instance-level public IPs for outbound | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-NAT-002 | **[required]** Associate NAT Gateway with a Standard SKU static public IP address<br /><br />NEVER: Do not use Dynamic allocation — NAT Gateway requires Static<br />NEVER: Do not use Basic SKU public IPs with NAT Gateway | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-NAT-003 | **[recommended]** Associate NAT Gateway with private subnets for controlled outbound connectivity<br /><br />NEVER: Do not assign NAT Gateway to GatewaySubnet — use on application subnets only | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-NAT-004 | **[recommended]** Enable diagnostic settings for NAT Gateway metrics<br /><br />NEVER: Do not omit diagnostic settings — SNAT exhaustion is undetectable without metrics | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not rely on default outbound access for internet connectivity
  **Instead**: Use NAT Gateway for deterministic, scalable outbound SNAT
- **Don't**: Do not attach multiple NAT Gateways to the same subnet
  **Instead**: Use a single NAT Gateway with multiple public IPs for scale

<details><summary>References</summary>

- [Azure NAT Gateway documentation](https://learn.microsoft.com/azure/nat-gateway/nat-overview)
- [NAT Gateway metrics and alerts](https://learn.microsoft.com/azure/nat-gateway/nat-metrics)

</details>

---

## Network Interface

**File**: `network-interface.policy.yaml`
**Services**: network-interface

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-NIC-001 | **[required]** Associate every NIC with a Network Security Group<br /><br />NEVER: Do not deploy NICs without NSG association<br />NEVER: Do not associate public IPs directly to NICs — use Bastion or internal LB | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-NIC-002 | **[required]** Do not assign public IP addresses directly to network interfaces<br /><br />NEVER: Do not add publicIPAddress to ipConfigurations<br />NEVER: Do not create NICs with open NSG rules allowing RDP (3389) or SSH (22) from Internet | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-NIC-003 | **[recommended]** Enable accelerated networking on supported VM sizes<br /><br />NEVER: Do not enable accelerated networking on unsupported VM sizes — deployment will fail | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-NIC-004 | **[recommended]** Use static private IP allocation for infrastructure VMs (domain controllers, DNS servers)<br /><br />NEVER: Do not use static IPs outside the subnet address range<br />NEVER: Do not hardcode IP addresses — use variables or parameters | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not deploy NICs without a Network Security Group
  **Instead**: Always associate an NSG with every NIC or its subnet
- **Don't**: Do not assign public IP addresses to NICs
  **Instead**: Use Azure Bastion for management and internal load balancers for application access

<details><summary>References</summary>

- [Network interface overview](https://learn.microsoft.com/azure/virtual-network/virtual-network-network-interface)
- [Accelerated networking](https://learn.microsoft.com/azure/virtual-network/accelerated-networking-overview)

</details>

---

## Private Endpoints

**File**: `private-endpoints.policy.yaml`
**Services**: private-endpoint

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-PE-001 | **[required]** Every private endpoint must have a Private DNS Zone, VNet Link, and DNS Zone Group<br /><br />NEVER: NEVER create a private endpoint without a corresponding Private DNS Zone<br />NEVER: NEVER create a Private DNS Zone without linking it to the VNet<br />NEVER: NEVER omit the privateDnsZoneGroups child resource on the private endpoint<br />NEVER: NEVER place private endpoints in delegated subnets<br />NEVER: NEVER set registrationEnabled to true on PE DNS zone links — only hub DNS zones use auto-registration | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-PE-002 | **[required]** Use correct Private DNS Zone names for each Azure service<br /><br />NEVER: NEVER use a custom DNS zone name — use the exact Azure-defined zone name for each service<br />NEVER: NEVER create duplicate DNS zones for the same service — reuse existing zones across private endpoints | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-PE-003 | **[required]** Use standard naming convention: pe-{resource-name} for private endpoints | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-PE-004 | **[recommended]** Centralize Private DNS Zones in a shared resource group for multi-resource architectures | `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not create a private endpoint without DNS configuration
  **Instead**: Always create DNS Zone + VNet Link + DNS Zone Group alongside every private endpoint
- **Don't**: Do not use custom DNS zone names
  **Instead**: Use the exact Azure-defined privatelink.*.* zone name for each service
- **Don't**: Do not place private endpoints in delegated subnets
  **Instead**: Use a dedicated PE subnet (snet-pe) without delegations

<details><summary>References</summary>

- [Private endpoint DNS integration](https://learn.microsoft.com/azure/private-link/private-endpoint-dns)
- [Private DNS zone values](https://learn.microsoft.com/azure/private-link/private-endpoint-dns#azure-services-dns-zone-configuration)
- [Private endpoint overview](https://learn.microsoft.com/azure/private-link/private-endpoint-overview)

</details>

---

## Public Ip

**File**: `public-ip.policy.yaml`
**Services**: public-ip

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-PIP-001 | **[required]** Deploy public IP addresses with Standard SKU and static allocation<br /><br />NEVER: Do not use Basic SKU — it is being retired September 2025<br />NEVER: Do not use Dynamic allocation with Standard SKU for load balancers or NAT gateways<br />NEVER: Do not deploy public IPs without DDoS protection in production | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-PIP-002 | **[required]** Deploy zone-redundant public IPs for production workloads<br /><br />NEVER: Do not deploy production public IPs without zone redundancy<br />NEVER: Do not mix zone-redundant IPs with zonal resources — they must be in the same zone or zone-redundant | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-PIP-003 | **[recommended]** Minimize the use of public IP addresses — prefer private endpoints and internal load balancers<br /><br />NEVER: Do not assign public IPs directly to VMs — use Bastion or internal LB<br />NEVER: Do not assign public IPs to databases, caches, or storage accounts — use private endpoints | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-PIP-004 | **[recommended]** Enable diagnostic settings for public IP address DDoS and flow logs<br /><br />NEVER: Do not omit DDoS logs on internet-facing public IPs | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use Basic SKU public IPs
  **Instead**: Always use Standard SKU — Basic is being retired
- **Don't**: Do not assign public IPs directly to virtual machines
  **Instead**: Use Azure Bastion for management access and internal load balancers for application traffic

<details><summary>References</summary>

- [Public IP address overview](https://learn.microsoft.com/azure/virtual-network/ip-services/public-ip-addresses)
- [Standard public IP migration](https://learn.microsoft.com/azure/virtual-network/ip-services/public-ip-basic-upgrade-guidance)

</details>

---

## Route Tables

**File**: `route-tables.policy.yaml`
**Services**: route-tables

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-UDR-001 | **[required]** Disable BGP route propagation on subnets with forced tunneling to an NVA or firewall<br /><br />NEVER: Do not leave disableBgpRoutePropagation as false when forcing traffic to an NVA<br />NEVER: Do not create routes with nextHopType 'Internet' in secured subnets — use firewall as next hop | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-UDR-002 | **[required]** Define explicit routes with valid next-hop types and addresses<br /><br />NEVER: Do not omit nextHopIpAddress when nextHopType is VirtualAppliance<br />NEVER: Do not use hardcoded IP addresses — use variables or references | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-UDR-003 | **[recommended]** Associate route tables with subnets explicitly in the subnet resource<br /><br />NEVER: Do not associate a route table with GatewaySubnet unless specifically required for forced tunneling<br />NEVER: Do not create subnets without both NSG and route table associations | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-UDR-004 | **[recommended]** Document all custom routes and their purpose with tags<br /><br />NEVER: Do not deploy route tables without descriptive tags | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not create overlapping routes with different next-hops
  **Instead**: Use most-specific prefix matching and validate route precedence
- **Don't**: Do not use the None next-hop type to silently drop traffic without logging
  **Instead**: Route to a firewall that logs dropped traffic for audit purposes

<details><summary>References</summary>

- [Virtual network traffic routing](https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview)
- [Route table tutorial](https://learn.microsoft.com/azure/virtual-network/tutorial-create-route-table-portal)

</details>

---

## Traffic Manager

**File**: `traffic-manager.policy.yaml`
**Services**: traffic-manager

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-TM-001 | **[required]** Configure Traffic Manager profile with appropriate routing method and HTTPS monitoring<br /><br />NEVER: Do not use HTTP monitoring — always use HTTPS for health probes<br />NEVER: Do not set TTL higher than 60 seconds for failover scenarios — increases failover time<br />NEVER: Do not use Traffic Manager without health monitoring enabled | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-TM-002 | **[required]** Configure endpoints with proper priority and geographic constraints<br /><br />NEVER: Do not configure all endpoints with the same priority in Priority routing — creates ambiguous failover<br />NEVER: Do not leave endpoints in Disabled state without documentation | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-TM-003 | **[recommended]** Enable diagnostic settings for Traffic Manager profile<br /><br />NEVER: Do not omit ProbeHealthStatusEvents — they are critical for failover diagnostics | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |
| AZ-TM-004 | **[recommended]** Use nested profiles for complex routing topologies<br /><br />NEVER: Do not set minChildEndpoints to 0 — profile will never fail over | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not use HTTP health monitoring for production endpoints
  **Instead**: Always use HTTPS monitoring with a proper health check path
- **Don't**: Do not use Traffic Manager with a single endpoint
  **Instead**: Use at least two endpoints in different regions for high availability

<details><summary>References</summary>

- [Traffic Manager documentation](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-overview)
- [Traffic Manager routing methods](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-routing-methods)

</details>

---

## Virtual Network

**File**: `virtual-network.policy.yaml`
**Services**: virtual-network

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-VNET-001 | **[required]** Create Virtual Network with planned address space and purpose-specific subnets<br /><br />NEVER: NEVER define subnets inline in the VNet body -- always create subnets as separate child resources to prevent Terraform/ARM drift<br />NEVER: NEVER create a subnet without an NSG attached<br />NEVER: NEVER use a /8 or /16 address space for POC -- use /20 or smaller to avoid address space waste<br />NEVER: NEVER overlap subnet address ranges<br />NEVER: NEVER use overlapping address spaces with peered VNets | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-VNET-002 | **[required]** Create Network Security Groups with explicit rules for every subnet | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-VNET-003 | **[required]** Use proper subnet delegation for Azure services that require it<br /><br />NEVER: NEVER create a subnet for App Service without Microsoft.Web/serverFarms delegation<br />NEVER: NEVER create a subnet for Container Apps without Microsoft.App/environments delegation<br />NEVER: NEVER delegate a private endpoint subnet — PE subnets must NOT have delegations<br />NEVER: NEVER share a delegated subnet between different service types | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-VNET-004 | **[required]** Plan subnet sizes according to service requirements<br /><br />NEVER: NEVER create an App Service integration subnet smaller than /26<br />NEVER: NEVER create a Container Apps subnet smaller than /23<br />NEVER: NEVER create a private endpoint subnet smaller than /27 | `cloud-architect`, `terraform-agent`, `bicep-agent` |
| AZ-VNET-005 | **[recommended]** Use standard naming convention for subnets: snet-{purpose} | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not create subnets without NSGs
  **Instead**: Attach an NSG to every subnet
- **Don't**: Do not use a single large subnet for all services
  **Instead**: Create purpose-specific subnets with appropriate delegations
- **Don't**: Do not use /8 or /16 address spaces for POC
  **Instead**: Use /20 or /22 for POC; plan for future growth without waste

<details><summary>References</summary>

- [Virtual network planning](https://learn.microsoft.com/azure/virtual-network/virtual-network-vnet-plan-design-arm)
- [Network security groups](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview)
- [Subnet delegation](https://learn.microsoft.com/azure/virtual-network/subnet-delegation-overview)

</details>

---

## Vpn Gateway

**File**: `vpn-gateway.policy.yaml`
**Services**: vpn-gateway

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-VPN-001 | **[required]** Deploy VPN Gateway with VpnGw2AZ or higher SKU for zone redundancy<br /><br />NEVER: Do not use Basic SKU — it is legacy and does not support AZ, BGP, or active-active<br />NEVER: Do not use PolicyBased VPN type — RouteBased is required for most scenarios<br />NEVER: Do not deploy single-instance VPN Gateway in production — use active-active | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-VPN-002 | **[required]** Use IKEv2 with custom IPsec/IKE policy for site-to-site connections<br /><br />NEVER: Do not use IKEv1 — it is deprecated and has known vulnerabilities<br />NEVER: Do not use DES or 3DES encryption — use AES256<br />NEVER: Do not hardcode sharedKey in templates — use Key Vault references or parameters<br />NEVER: Do not use DHGroup1 or DHGroup2 — use DHGroup14 or higher | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-VPN-003 | **[required]** Deploy GatewaySubnet with /27 or larger prefix for VPN Gateway<br /><br />NEVER: Do not name the subnet anything other than GatewaySubnet<br />NEVER: Do not use a prefix smaller than /27<br />NEVER: Do not attach NSG to GatewaySubnet — it is not supported for VPN Gateway<br />NEVER: Do not attach route tables to GatewaySubnet unless specifically required | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-VPN-004 | **[recommended]** Enable diagnostic settings for VPN Gateway tunnel and route logs<br /><br />NEVER: Do not omit TunnelDiagnosticLog — it is the primary source for VPN troubleshooting | `terraform-agent`, `bicep-agent`, `cloud-architect`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not deploy a single-instance VPN Gateway for production
  **Instead**: Use active-active configuration with two public IPs for high availability
- **Don't**: Do not store VPN shared keys in plain text in source control
  **Instead**: Use Key Vault references or secure parameters for shared keys

<details><summary>References</summary>

- [VPN Gateway documentation](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpngateways)
- [IPsec/IKE policy for VPN](https://learn.microsoft.com/azure/vpn-gateway/ipsec-ike-policy-howto)

</details>

---

## Waf Policy

**File**: `waf-policy.policy.yaml`
**Services**: waf-policy

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-WAF-001 | **[required]** Deploy WAF policy in Prevention mode with OWASP 3.2 managed rule set and bot protection<br /><br />NEVER: Never set WAF mode to Detection in production — always use Prevention<br />NEVER: Never disable requestBodyCheck — it is required for SQL injection and XSS detection<br />NEVER: Never remove OWASP managed rule set — only add exclusions for verified false positives<br />NEVER: Never add broad exclusions (e.g., entire rule groups) without documenting justification<br />NEVER: Never deploy Application Gateway without WAF policy association | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-WAF-002 | **[required]** Enable request body inspection and set appropriate size limits | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-WAF-003 | **[recommended]** Add custom rules for geo-filtering and rate limiting before managed rules | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-WAF-004 | **[recommended]** Configure WAF exclusions only for verified false positives with documented justification | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |

### Anti-Patterns

- **Don't**: Do not use Detection mode in production
  **Instead**: Set mode to Prevention to actively block attacks
- **Don't**: Do not add broad WAF exclusions without justification
  **Instead**: Add targeted exclusions for specific rules and request fields with documented false positive evidence

<details><summary>References</summary>

- [Azure WAF on Application Gateway](https://learn.microsoft.com/azure/web-application-firewall/ag/ag-overview)
- [WAF policy configuration](https://learn.microsoft.com/azure/web-application-firewall/ag/policy-overview)

</details>

---
