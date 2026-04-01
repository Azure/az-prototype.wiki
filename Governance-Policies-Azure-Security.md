# Azure Security Policies

**4 services, 16 rules**

---

## Defender

**File**: `defender.policy.yaml`
**Services**: defender-for-cloud

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| DEF-001 | required | Enable Microsoft Defender for Cloud on all resource types used in the deployment |
| DEF-002 | required | Enable auto-provisioning of security agents and vulnerability assessment |
| DEF-003 | required | Configure security contact for alert notifications |
| DEF-004 | recommended | Enable continuous export of Defender alerts to Log Analytics |

**DEF-001 Prohibitions:**
- Never set pricingTier to Free for production subscriptions
- Never disable Defender for ARM — it monitors control plane operations
- Never skip Defender for Key Vault when Key Vault is deployed
- Never disable Defender for Storage when storage accounts exist

**DEF-003 Prohibitions:**
- Never disable alert notifications for Owner and ServiceAdmin roles
- Never set minimalSeverity to High — Medium ensures broader coverage

### Anti-Patterns

- **Don't**: Do not use Free tier Defender in production
  **Instead**: Enable Standard tier on all resource types used in the deployment
- **Don't**: Do not skip security contact configuration
  **Instead**: Configure security contact email with alert notifications enabled

### References

- [Microsoft Defender for Cloud documentation](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-cloud-introduction)
- [Defender for Cloud pricing tiers](https://learn.microsoft.com/azure/defender-for-cloud/enhanced-security-features-overview)

---

## Key Vault

**File**: `key-vault.policy.yaml`
**Services**: key-vault

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| KV-001 | required | Create Key Vault with RBAC authorization, soft-delete, purge protection, and public access disabled |
| KV-002 | required | Assign Key Vault RBAC roles to application identities |

**KV-001 Prohibitions:**
- NEVER set enableRbacAuthorization to false — do not use access policies
- NEVER set enableSoftDelete to false
- NEVER set enablePurgeProtection to false
- NEVER set publicNetworkAccess to Enabled
- NEVER use service principal secrets to access Key Vault — use managed identity

### Anti-Patterns

- **Don't**: Do not use access policies for authorization
  **Instead**: Set enableRbacAuthorization = true and use role assignments
- **Don't**: Do not disable soft-delete or purge protection
  **Instead**: Keep both enabled with at least 90-day retention
- **Don't**: Do not use service principal secrets to access Key Vault
  **Instead**: Use managed identity with Key Vault RBAC roles

### References

- [Key Vault best practices](https://learn.microsoft.com/azure/key-vault/general/best-practices)
- [Key Vault RBAC](https://learn.microsoft.com/azure/key-vault/general/rbac-guide)
- [Key Vault private endpoints](https://learn.microsoft.com/azure/key-vault/general/private-link-service)

---

## Managed Hsm

**File**: `managed-hsm.policy.yaml`
**Services**: managed-hsm

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| HSM-001 | required | Deploy Managed HSM with multiple administrators, RBAC authorization, and no public access |
| HSM-002 | required | Enable soft delete with 90-day retention and purge protection |
| HSM-003 | required | Download and securely store the security domain immediately after HSM activation |
| HSM-004 | required | Separate Crypto Officer and Crypto User roles — enforce dual control |
| HSM-005 | recommended | Enable diagnostic logging for all key operations to Log Analytics |

**HSM-001 Prohibitions:**
- Never deploy with fewer than 3 initial admin object IDs — prevents lockout
- Never disable soft delete or purge protection
- Never set softDeleteRetentionInDays below 90
- Never set networkAcls bypass to AzureServices unless explicitly required
- Never set publicNetworkAccess to Enabled
- Never combine Crypto Officer and Crypto User roles on the same identity
- Never skip security domain download after initial activation

### Anti-Patterns

- **Don't**: Do not deploy HSM with a single administrator
  **Instead**: Specify at least 3 initialAdminObjectIds for quorum-based administration
- **Don't**: Do not disable soft delete or purge protection
  **Instead**: Always enable both with softDeleteRetentionInDays set to 90
- **Don't**: Do not combine Crypto Officer and Crypto User on the same identity
  **Instead**: Use separate identities for key management (Officer) and key usage (User)

### References

- [Azure Managed HSM documentation](https://learn.microsoft.com/azure/key-vault/managed-hsm/overview)
- [Managed HSM best practices](https://learn.microsoft.com/azure/key-vault/managed-hsm/best-practices)

---

## Sentinel

**File**: `sentinel.policy.yaml`
**Services**: sentinel

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| SNTL-001 | required | Deploy Microsoft Sentinel on a dedicated Log Analytics workspace with onboarding state enabled |
| SNTL-002 | required | Enable core data connectors for Azure Activity, Entra ID, and Defender for Cloud |
| SNTL-003 | required | Enable the Fusion alert rule for ML-based multi-stage attack detection |
| SNTL-004 | recommended | Configure automation rules for common incident response playbooks |
| SNTL-005 | recommended | Set up workspace-level RBAC with Microsoft Sentinel-specific roles |

**SNTL-001 Prohibitions:**
- Never deploy Sentinel on a shared operational Log Analytics workspace — use a dedicated security workspace
- Never set retention below 90 days for Sentinel workspaces
- Never disable the Fusion alert rule — it is the primary ML-based threat detection mechanism
- Never hardcode tenant IDs in data connector configurations
- Never grant Microsoft Sentinel Contributor to analysts — use Responder for incident management

### Anti-Patterns

- **Don't**: Do not deploy Sentinel on a shared operational workspace
  **Instead**: Use a dedicated Log Analytics workspace for security monitoring with appropriate retention
- **Don't**: Do not disable built-in Fusion detection
  **Instead**: Keep Fusion enabled as it provides ML-based multi-stage attack correlation

### References

- [Microsoft Sentinel documentation](https://learn.microsoft.com/azure/sentinel/overview)
- [Sentinel data connectors](https://learn.microsoft.com/azure/sentinel/connect-data-sources)

---
