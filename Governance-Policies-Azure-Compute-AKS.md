# AKS
Governance policies for AKS

**Domain:** `azure-compute`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>AKS with Azure AD RBAC and workload identity</td><td>Complete AKS deployment with private cluster, Azure AD RBAC, workload identity, VNet integration, and container monitoring</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use service principal for AKS identity</td><td>Use user-assigned managed identity</td></tr>
<tr><td>Do not expose API server publicly</td><td>Enable private cluster with enablePrivateCluster = true</td></tr>
<tr><td>Do not use kubenet network plugin</td><td>Use azure CNI for full VNet integration</td></tr>
<tr><td>Do not use pod identity (deprecated)</td><td>Use workload identity with OIDC issuer</td></tr>
</tbody>
</table>

### References

- [AKS best practices](https://learn.microsoft.com/azure/aks/best-practices)
- [AKS private clusters](https://learn.microsoft.com/azure/aks/private-clusters)
- [AKS workload identity](https://learn.microsoft.com/azure/aks/workload-identity-overview)
- [AKS Azure AD integration](https://learn.microsoft.com/azure/aks/managed-azure-ad)
- [WAF: AKS service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-kubernetes-service)
- [Microsoft Defender for Containers](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-containers-introduction)
- [Azure Policy for AKS](https://learn.microsoft.com/azure/aks/use-azure-policy)

<hr />

### Checks (11)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-AKS-001">AZ-AKS-001</a></td><td>Required</td><td>Create AKS cluster with Azure AD RBAC, workload identity, private cluster, and managed identity</td></tr>
<tr><td><a href="#AZ-AKS-002">AZ-AKS-002</a></td><td>Required</td><td>Enable OMS agent addon for container monitoring</td></tr>
<tr><td><a href="#AZ-AKS-003">AZ-AKS-003</a></td><td>Required</td><td>Use VNet integration with azure CNI for network policy support</td></tr>
<tr><td><a href="#AZ-AKS-004">AZ-AKS-004</a></td><td>Recommended</td><td>Use Free tier for POC, Standard tier for production</td></tr>
<tr><td><a href="#AZ-AKS-005">AZ-AKS-005</a></td><td>Recommended</td><td>Enable cluster autoscaler on node pools</td></tr>
<tr><td><a href="#AZ-AKS-006">AZ-AKS-006</a></td><td>Required</td><td>Enable Microsoft Defender for Containers on the cluster</td></tr>
<tr><td><a href="#AZ-AKS-007">AZ-AKS-007</a></td><td>Required</td><td>Enable Azure Policy addon for AKS to enforce pod security and compliance</td></tr>
<tr><td><a href="#AZ-AKS-008">AZ-AKS-008</a></td><td>Recommended</td><td>Disable local accounts and enforce Microsoft Entra ID-only authentication</td></tr>
<tr><td><a href="#AZ-AKS-009">AZ-AKS-009</a></td><td>Recommended</td><td>Use availability zones for AKS node pools</td></tr>
<tr><td><a href="#AZ-AKS-010">AZ-AKS-010</a></td><td>Recommended</td><td>Use NAT gateway for clusters with many concurrent outbound connections</td></tr>
<tr><td><a href="#AZ-AKS-011">AZ-AKS-011</a></td><td>Recommended</td><td>Use the AKS uptime SLA (Standard tier) for production-grade clusters</td></tr>
</tbody>
</table>

<hr />

## AZ-AKS-001
Create AKS cluster with Azure AD RBAC, workload identity, private cluster, and managed identity

**Severity:** Required  
**Rationale:** Azure AD RBAC centralizes access control; workload identity eliminates pod-level secrets; private cluster prevents API server exposure; managed identity eliminates service principal credential management  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.{location}.azmk8s.io</td><td>Private DNS zone for AKS private cluster API server resolution</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Network Contributor</td><td>Network Contributor role for AKS identity on the VNet subnet</td></tr>
</tbody>
</table>

<hr />

## AZ-AKS-002
Enable OMS agent addon for container monitoring

**Severity:** Required  
**Rationale:** Container Insights provides CPU, memory, pod health, and log collection for troubleshooting  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## AZ-AKS-003
Use VNet integration with azure CNI for network policy support

**Severity:** Required  
**Rationale:** Azure CNI assigns pod IPs from the VNet, enabling NSGs, network policies, and private endpoint connectivity  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## AZ-AKS-004
Use Free tier for POC, Standard tier for production

**Severity:** Recommended  
**Rationale:** Free tier has limited SLA; Standard provides 99.95% uptime SLA  
**Agents:** `cloud-architect, cost-analyst`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## AZ-AKS-005
Enable cluster autoscaler on node pools

**Severity:** Recommended  
**Rationale:** Automatically scales nodes based on pod scheduling demand; reduces idle cost  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## AZ-AKS-006
Enable Microsoft Defender for Containers on the cluster

**Severity:** Required  
**Rationale:** WAF Security: Provides runtime threat detection, vulnerability scanning, and security monitoring for clusters, containers, and applications  
**Agents:** `cloud-architect, security-reviewer`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## AZ-AKS-007
Enable Azure Policy addon for AKS to enforce pod security and compliance

**Severity:** Required  
**Rationale:** WAF Security: Azure Policy applies at-scale enforcement and safeguards on clusters in a centralized, consistent manner, controlling pod functions and detecting policy violations  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, security-reviewer`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## AZ-AKS-008
Disable local accounts and enforce Microsoft Entra ID-only authentication

**Severity:** Recommended  
**Rationale:** WAF Security: Disabling local accounts ensures all cluster access flows through Microsoft Entra ID, providing centralized identity and auditable access control  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, security-reviewer`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## AZ-AKS-009
Use availability zones for AKS node pools

**Severity:** Recommended  
**Rationale:** WAF Reliability: Distributes AKS agent nodes across physically separate datacenters, ensuring nodes continue running even if one zone goes down  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## AZ-AKS-010
Use NAT gateway for clusters with many concurrent outbound connections

**Severity:** Recommended  
**Rationale:** WAF Reliability: NAT Gateway supports reliable egress traffic at scale, avoiding reliability problems from Azure Load Balancer SNAT port exhaustion  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## AZ-AKS-011
Use the AKS uptime SLA (Standard tier) for production-grade clusters

**Severity:** Recommended  
**Rationale:** WAF Reliability: Standard tier provides 99.95% uptime SLA for the Kubernetes API server endpoint, higher availability guarantees than the Free tier  
**Agents:** `cloud-architect, cost-analyst`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />
