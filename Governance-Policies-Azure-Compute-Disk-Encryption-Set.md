# Disk Encryption Set
Governance policies for Disk Encryption Set

**Domain:** `azure-compute`

### Patterns

| Name | Description |
| ---- | ----------- |
| Disk Encryption Set with CMK and auto-rotation | Customer-managed key encryption with automatic key rotation |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not rely solely on platform-managed encryption when compliance requires CMK | Deploy a Disk Encryption Set with customer-managed keys from Key Vault |
| Do not store encryption keys in the same Key Vault as application secrets | Use a dedicated Key Vault for disk encryption keys with restricted access |

### References

- [Disk Encryption Sets documentation](https://learn.microsoft.com/azure/virtual-machines/disk-encryption)
- [Customer-managed keys for managed disks](https://learn.microsoft.com/azure/virtual-machines/disk-encryption-overview)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-DES-001](#AZ-DES-001)</span> | Required | Create Disk Encryption Set with customer-managed key from Key Vault |
| <span style="text-wrap:nowrap;">[AZ-DES-002](#AZ-DES-002)</span> | Required | Grant the Disk Encryption Set identity access to the Key Vault |
| <span style="text-wrap:nowrap;">[AZ-DES-003](#AZ-DES-003)</span> | Required | Enable automatic key rotation to latest key version |
| <span style="text-wrap:nowrap;">[AZ-DES-004](#AZ-DES-004)</span> | Recommended | Use EncryptionAtRestWithPlatformAndCustomerKeys for double encryption |

<hr />

## AZ-DES-001
Create Disk Encryption Set with customer-managed key from Key Vault

**Severity:** Required  
**Rationale:** Customer-managed keys (CMK) provide control over encryption keys and meet compliance requirements  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/diskEncryptionSets

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">kv-cmk</span> | Key Vault with purge protection enabled for storing CMK encryption keys |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults/keys</span> | <span style="text-wrap:nowrap;">des-cmk-key</span> | RSA 2048-bit or higher encryption key for Disk Encryption Set |
| <span style="text-wrap:nowrap;">Microsoft.Authorization/roleAssignments</span> | <span style="text-wrap:nowrap;">Key Vault Crypto Service Encryption User</span> | Grants DES identity permission to use Key Vault encryption keys |

<hr />

## AZ-DES-002
Grant the Disk Encryption Set identity access to the Key Vault

**Severity:** Required  
**Rationale:** Without Key Vault access, the DES cannot retrieve the encryption key and disk operations will fail  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/diskEncryptionSets

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Compute/diskEncryptionSets</span> | <span style="text-wrap:nowrap;">des-cmk</span> | Disk Encryption Set with system-assigned identity for Key Vault access |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">kv-cmk</span> | Key Vault with RBAC authorization for DES key access |

<hr />

## AZ-DES-003
Enable automatic key rotation to latest key version

**Severity:** Required  
**Rationale:** Manual key rotation risks service disruption if keys expire; automatic rotation ensures continuity  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/diskEncryptionSets

<hr />

## AZ-DES-004
Use EncryptionAtRestWithPlatformAndCustomerKeys for double encryption

**Severity:** Recommended  
**Rationale:** Double encryption uses both platform-managed and customer-managed keys for defense in depth  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Compute/diskEncryptionSets

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">kv-cmk</span> | Key Vault with purge protection for double-encryption keys |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults/keys</span> | <span style="text-wrap:nowrap;">des-double-enc-key</span> | RSA encryption key for platform-and-customer double encryption |

<hr />
