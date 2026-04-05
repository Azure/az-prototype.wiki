# Disk Encryption Set
Governance policies for Disk Encryption Set

**Domain:** `azure-compute`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Disk Encryption Set with CMK and auto-rotation</td><td>Customer-managed key encryption with automatic key rotation</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not rely solely on platform-managed encryption when compliance requires CMK</td><td>Deploy a Disk Encryption Set with customer-managed keys from Key Vault</td></tr>
<tr><td>Do not store encryption keys in the same Key Vault as application secrets</td><td>Use a dedicated Key Vault for disk encryption keys with restricted access</td></tr>
</tbody>
</table>

### References

- [Disk Encryption Sets documentation](https://learn.microsoft.com/azure/virtual-machines/disk-encryption)
- [Customer-managed keys for managed disks](https://learn.microsoft.com/azure/virtual-machines/disk-encryption-overview)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-DES-001">AZ-DES-001</a></td><td>Required</td><td>Create Disk Encryption Set with customer-managed key from Key Vault</td></tr>
<tr><td><a href="#AZ-DES-002">AZ-DES-002</a></td><td>Required</td><td>Grant the Disk Encryption Set identity access to the Key Vault</td></tr>
<tr><td><a href="#AZ-DES-003">AZ-DES-003</a></td><td>Required</td><td>Enable automatic key rotation to latest key version</td></tr>
<tr><td><a href="#AZ-DES-004">AZ-DES-004</a></td><td>Recommended</td><td>Use EncryptionAtRestWithPlatformAndCustomerKeys for double encryption</td></tr>
</tbody>
</table>

<hr />

## AZ-DES-001
Create Disk Encryption Set with customer-managed key from Key Vault

**Severity:** Required  
**Rationale:** Customer-managed keys (CMK) provide control over encryption keys and meet compliance requirements  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/diskEncryptionSets

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.KeyVault/vaults</td><td>kv-cmk</td><td>Key Vault with purge protection enabled for storing CMK encryption keys</td></tr>
<tr><td>Microsoft.KeyVault/vaults/keys</td><td>des-cmk-key</td><td>RSA 2048-bit or higher encryption key for Disk Encryption Set</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Key Vault Crypto Service Encryption User</td><td>Grants DES identity permission to use Key Vault encryption keys</td></tr>
</tbody>
</table>

<hr />

## AZ-DES-002
Grant the Disk Encryption Set identity access to the Key Vault

**Severity:** Required  
**Rationale:** Without Key Vault access, the DES cannot retrieve the encryption key and disk operations will fail  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/diskEncryptionSets

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Compute/diskEncryptionSets</td><td>des-cmk</td><td>Disk Encryption Set with system-assigned identity for Key Vault access</td></tr>
<tr><td>Microsoft.KeyVault/vaults</td><td>kv-cmk</td><td>Key Vault with RBAC authorization for DES key access</td></tr>
</tbody>
</table>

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

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.KeyVault/vaults</td><td>kv-cmk</td><td>Key Vault with purge protection for double-encryption keys</td></tr>
<tr><td>Microsoft.KeyVault/vaults/keys</td><td>des-double-enc-key</td><td>RSA encryption key for platform-and-customer double encryption</td></tr>
</tbody>
</table>

<hr />
