# Azure Compute Policies

**6 services, 32 rules**

---

## Aks

**File**: `aks.policy.yaml`
**Services**: aks

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| AKS-001 | required | Create AKS cluster with Azure AD RBAC, workload identity, private cluster, and managed identity |
| AKS-002 | required | Enable OMS agent addon for container monitoring |
| AKS-003 | required | Use VNet integration with azure CNI for network policy support |
| AKS-004 | recommended | Use Free tier for POC, Standard tier for production |
| AKS-005 | recommended | Enable cluster autoscaler on node pools |
| AKS-006 | required | Enable Microsoft Defender for Containers on the cluster |
| AKS-007 | required | Enable Azure Policy addon for AKS to enforce pod security and compliance |
| AKS-008 | recommended | Disable local accounts and enforce Microsoft Entra ID-only authentication |
| AKS-009 | recommended | Use availability zones for AKS node pools |
| AKS-010 | recommended | Use NAT gateway for clusters with many concurrent outbound connections |
| AKS-011 | recommended | Use the AKS uptime SLA (Standard tier) for production-grade clusters |

**AKS-001 Prohibitions:**
- NEVER set enableRBAC to false — Kubernetes RBAC must always be enabled
- NEVER set enablePrivateCluster to false — API server must not be publicly accessible
- NEVER use service principal (servicePrincipalProfile) — use managed identity
- NEVER use kubenet network plugin — use azure CNI for VNet integration
- NEVER disable workload identity — it replaces pod identity and AAD pod identity (both deprecated)
- NEVER use local accounts — set disableLocalAccounts to true in production

### Anti-Patterns

- **Don't**: Do not use service principal for AKS identity
  **Instead**: Use user-assigned managed identity
- **Don't**: Do not expose API server publicly
  **Instead**: Enable private cluster with enablePrivateCluster = true
- **Don't**: Do not use kubenet network plugin
  **Instead**: Use azure CNI for full VNet integration
- **Don't**: Do not use pod identity (deprecated)
  **Instead**: Use workload identity with OIDC issuer

### References

- [AKS best practices](https://learn.microsoft.com/azure/aks/best-practices)
- [AKS private clusters](https://learn.microsoft.com/azure/aks/private-clusters)
- [AKS workload identity](https://learn.microsoft.com/azure/aks/workload-identity-overview)
- [AKS Azure AD integration](https://learn.microsoft.com/azure/aks/managed-azure-ad)
- [WAF: AKS service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-kubernetes-service)
- [Microsoft Defender for Containers](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-containers-introduction)
- [Azure Policy for AKS](https://learn.microsoft.com/azure/aks/use-azure-policy)

---

## Batch

**File**: `batch.policy.yaml`
**Services**: batch

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| BATCH-001 | required | Deploy Azure Batch account with managed identity, no public access, and user-subscription pool allocation mode |
| BATCH-002 | required | Deploy Batch pools with VNet injection and no public IP for compute nodes |
| BATCH-003 | recommended | Configure auto-scale formulas for cost optimization |
| BATCH-004 | recommended | Use container task execution for reproducible and isolated job processing |

**BATCH-001 Prohibitions:**
- Never use shared key authentication — set allowedAuthenticationModes to AAD only
- Never hardcode storage account keys in auto-storage config — use BatchAccountManagedIdentity
- Never set publicNetworkAccess to Enabled without network profile restrictions
- Never use BatchService pool allocation mode when VNet control is required
- Never embed secrets in task command lines — use Key Vault references

### Anti-Patterns

- **Don't**: Do not use shared key authentication for Batch
  **Instead**: Set allowedAuthenticationModes to AAD only and use managed identity
- **Don't**: Do not deploy pools with public IP addresses
  **Instead**: Use VNet injection with publicIPAddressConfiguration set to NoPublicIPAddresses

### References

- [Azure Batch security best practices](https://learn.microsoft.com/azure/batch/security-best-practices)
- [Batch account with private endpoints](https://learn.microsoft.com/azure/batch/private-connectivity)

---

## Container Instances

**File**: `container-instances.policy.yaml`
**Services**: container-instances

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| ACI-001 | required | Deploy Azure Container Instances with managed identity, VNet injection, and no public IP |
| ACI-002 | required | Use secure environment variables or Key Vault references for secrets |
| ACI-003 | recommended | Set resource limits and requests on all containers |
| ACI-004 | recommended | Pull images from a private registry using managed identity |

**ACI-001 Prohibitions:**
- Never hardcode registry passwords in imageRegistryCredentials — use managed identity
- Never set ipAddress.type to Public for production workloads
- Never pass secrets as plain-text environment variables — use secure environment variables or Key Vault
- Never omit resource limits — always set both requests and limits for cpu and memory
- Never use latest tag for container images — always pin to a specific version or digest

### Anti-Patterns

- **Don't**: Do not deploy containers with public IP addresses
  **Instead**: Use VNet injection with ipAddress.type=Private and subnetIds
- **Don't**: Do not use registry passwords for image pull
  **Instead**: Use managed identity with AcrPull role assignment on the container registry

### References

- [Azure Container Instances documentation](https://learn.microsoft.com/azure/container-instances/container-instances-overview)
- [ACI VNet deployment](https://learn.microsoft.com/azure/container-instances/container-instances-vnet)

---

## Disk Encryption Set

**File**: `disk-encryption-set.policy.yaml`
**Services**: disk-encryption-set

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| DES-001 | required | Create Disk Encryption Set with customer-managed key from Key Vault |
| DES-002 | required | Grant the Disk Encryption Set identity access to the Key Vault |
| DES-003 | required | Enable automatic key rotation to latest key version |
| DES-004 | recommended | Use EncryptionAtRestWithPlatformAndCustomerKeys for double encryption |

**DES-001 Prohibitions:**
- Do not use EncryptionAtRestWithPlatformKey when CMK is required by policy
- Do not disable rotationToLatestKeyVersionEnabled — manual rotation causes outages on key expiry
- Do not use a Key Vault without purge protection — key deletion would make disks inaccessible

**DES-002 Prohibitions:**
- Do not use access policies for Key Vault when using RBAC authorization model
- Do not grant Key Vault Administrator to the DES — use least-privilege Crypto Service Encryption User

**DES-003 Prohibitions:**
- Do not pin keyUrl to a specific key version when auto-rotation is enabled
- Do not disable auto-rotation without an explicit key rotation procedure

**DES-004 Prohibitions:**
- Do not use double encryption on ultra-performance workloads without measuring impact

### Anti-Patterns

- **Don't**: Do not rely solely on platform-managed encryption when compliance requires CMK
  **Instead**: Deploy a Disk Encryption Set with customer-managed keys from Key Vault
- **Don't**: Do not store encryption keys in the same Key Vault as application secrets
  **Instead**: Use a dedicated Key Vault for disk encryption keys with restricted access

### References

- [Disk Encryption Sets documentation](https://learn.microsoft.com/azure/virtual-machines/disk-encryption)
- [Customer-managed keys for managed disks](https://learn.microsoft.com/azure/virtual-machines/disk-encryption-overview)

---

## Virtual Machines

**File**: `virtual-machines.policy.yaml`
**Services**: virtual-machines

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| VM-001 | required | Deploy VMs with managed identity, SSH key auth (Linux), and no public IP |
| VM-002 | required | Enable Trusted Launch with Secure Boot and vTPM |
| VM-003 | required | Enable encryption at host and use Disk Encryption Sets for CMK |
| VM-004 | recommended | Install Azure Monitor Agent and configure data collection rules |
| VM-005 | recommended | Enable automatic OS patching with AutomaticByPlatform mode |

**VM-001 Prohibitions:**
- Do not use password authentication for Linux VMs — use SSH keys
- Do not hardcode adminPassword in templates — use Key Vault references
- Do not assign public IPs to VMs — use Bastion for management access
- Do not deploy VMs without managed identity
- Do not use unmanaged disks — always use managed disks

**VM-002 Prohibitions:**
- Do not disable Secure Boot or vTPM unless specific workload requires it
- Do not use Gen1 images with Trusted Launch — requires Gen2 images

**VM-003 Prohibitions:**
- Do not rely solely on platform-managed encryption when compliance requires CMK

**VM-004 Prohibitions:**
- Do not use the legacy Microsoft Monitoring Agent (MMA) — it is deprecated

**VM-005 Prohibitions:**
- Do not use Manual patch mode without an explicit patching procedure

### Anti-Patterns

- **Don't**: Do not use password authentication for Linux VMs
  **Instead**: Use SSH key authentication with disablePasswordAuthentication: true
- **Don't**: Do not assign public IPs directly to VMs
  **Instead**: Use Azure Bastion for management and internal load balancers for application access
- **Don't**: Do not deploy VMs without encryption at host
  **Instead**: Enable encryptionAtHost: true in the security profile

### References

- [Virtual machines documentation](https://learn.microsoft.com/azure/virtual-machines/overview)
- [Trusted Launch for VMs](https://learn.microsoft.com/azure/virtual-machines/trusted-launch)
- [Azure Monitor Agent](https://learn.microsoft.com/azure/azure-monitor/agents/azure-monitor-agent-overview)

---

## Vmss

**File**: `vmss.policy.yaml`
**Services**: vmss

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| VMSS-001 | required | Deploy VMSS with Flexible orchestration mode, managed identity, and zone distribution |
| VMSS-002 | required | Enable encryption at host for VMSS instances |
| VMSS-003 | required | Configure autoscale rules based on relevant metrics |
| VMSS-004 | recommended | Enable automatic OS upgrades and automatic instance repairs |

**VMSS-001 Prohibitions:**
- Do not use Uniform orchestration mode for new deployments — Flexible is recommended
- Do not use password authentication for Linux — use SSH keys
- Do not hardcode adminPassword in templates — use Key Vault references
- Do not deploy VMSS without NSG on network interfaces
- Do not assign public IPs to VMSS instances — use internal LB and Bastion

**VMSS-002 Prohibitions:**
- Do not disable encryption at host — temp disks and caches would be unencrypted

**VMSS-003 Prohibitions:**
- Do not set minimum capacity to 0 in production — leaves no instances for traffic
- Do not use only scale-out rules without scale-in — costs will grow unbounded

**VMSS-004 Prohibitions:**
- Do not enable automatic repairs without a health probe — repairs need health signal

### Anti-Patterns

- **Don't**: Do not use Uniform orchestration for new VMSS deployments
  **Instead**: Use Flexible orchestration mode for better availability and flexibility
- **Don't**: Do not use password authentication for Linux VMSS instances
  **Instead**: Use SSH key authentication with disablePasswordAuthentication: true

### References

- [VMSS documentation](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview)
- [Flexible orchestration mode](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes)

---
