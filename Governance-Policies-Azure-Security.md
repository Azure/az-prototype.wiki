# Azure Security Policies

**4 services, 16 rules**

---

## Defender

**File**: `defender.policy.yaml`
**Services**: defender-for-cloud

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-DEF-001 | **[required]** Enable Microsoft Defender for Cloud on all resource types used in the deployment<br /><br />NEVER: Never set pricingTier to Free for production subscriptions<br />NEVER: Never disable Defender for ARM — it monitors control plane operations<br />NEVER: Never skip Defender for Key Vault when Key Vault is deployed<br />NEVER: Never disable Defender for Storage when storage accounts exist | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-DEF-002 | **[required]** Enable auto-provisioning of security agents and vulnerability assessment | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-DEF-003 | **[required]** Configure security contact for alert notifications<br /><br />NEVER: Never disable alert notifications for Owner and ServiceAdmin roles<br />NEVER: Never set minimalSeverity to High — Medium ensures broader coverage | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-DEF-004 | **[recommended]** Enable continuous export of Defender alerts to Log Analytics | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not use Free tier Defender in production
  **Instead**: Enable Standard tier on all resource types used in the deployment
- **Don't**: Do not skip security contact configuration
  **Instead**: Configure security contact email with alert notifications enabled

<details><summary>References</summary>

- [Microsoft Defender for Cloud documentation](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-cloud-introduction)
- [Defender for Cloud pricing tiers](https://learn.microsoft.com/azure/defender-for-cloud/enhanced-security-features-overview)

</details>

---

## Key Vault

**File**: `key-vault.policy.yaml`
**Services**: key-vault

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-KV-001 | **[required]** Create Key Vault with RBAC authorization, soft-delete, purge protection, and public access disabled<br /><br />NEVER: NEVER set enableRbacAuthorization to false — do not use access policies<br />NEVER: NEVER set enableSoftDelete to false<br />NEVER: NEVER set enablePurgeProtection to false<br />NEVER: NEVER set publicNetworkAccess to Enabled<br />NEVER: NEVER use service principal secrets to access Key Vault — use managed identity | `terraform-agent`, `bicep-agent`, `cloud-architect` |
| AZ-KV-002 | **[required]** Assign Key Vault RBAC roles to application identities | `terraform-agent`, `bicep-agent`, `cloud-architect` |

### Anti-Patterns

- **Don't**: Do not use access policies for authorization
  **Instead**: Set enableRbacAuthorization = true and use role assignments
- **Don't**: Do not disable soft-delete or purge protection
  **Instead**: Keep both enabled with at least 90-day retention
- **Don't**: Do not use service principal secrets to access Key Vault
  **Instead**: Use managed identity with Key Vault RBAC roles

<details><summary>References</summary>

- [Key Vault best practices](https://learn.microsoft.com/azure/key-vault/general/best-practices)
- [Key Vault RBAC](https://learn.microsoft.com/azure/key-vault/general/rbac-guide)
- [Key Vault private endpoints](https://learn.microsoft.com/azure/key-vault/general/private-link-service)

</details>

---

## Managed Hsm

**File**: `managed-hsm.policy.yaml`
**Services**: managed-hsm

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-HSM-001 | **[required]** Deploy Managed HSM with multiple administrators, RBAC authorization, and no public access<br /><br />NEVER: Never deploy with fewer than 3 initial admin object IDs — prevents lockout<br />NEVER: Never disable soft delete or purge protection<br />NEVER: Never set softDeleteRetentionInDays below 90<br />NEVER: Never set networkAcls bypass to AzureServices unless explicitly required<br />NEVER: Never set publicNetworkAccess to Enabled<br />NEVER: Never combine Crypto Officer and Crypto User roles on the same identity<br />NEVER: Never skip security domain download after initial activation | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-HSM-002 | **[required]** Enable soft delete with 90-day retention and purge protection | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-HSM-003 | **[required]** Download and securely store the security domain immediately after HSM activation | `cloud-architect`, `security-reviewer` |
| AZ-HSM-004 | **[required]** Separate Crypto Officer and Crypto User roles — enforce dual control | `cloud-architect`, `security-reviewer` |
| AZ-HSM-005 | **[recommended]** Enable diagnostic logging for all key operations to Log Analytics | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer`, `monitoring-agent` |

### Anti-Patterns

- **Don't**: Do not deploy HSM with a single administrator
  **Instead**: Specify at least 3 initialAdminObjectIds for quorum-based administration
- **Don't**: Do not disable soft delete or purge protection
  **Instead**: Always enable both with softDeleteRetentionInDays set to 90
- **Don't**: Do not combine Crypto Officer and Crypto User on the same identity
  **Instead**: Use separate identities for key management (Officer) and key usage (User)

<details><summary>References</summary>

- [Azure Managed HSM documentation](https://learn.microsoft.com/azure/key-vault/managed-hsm/overview)
- [Managed HSM best practices](https://learn.microsoft.com/azure/key-vault/managed-hsm/best-practices)

</details>

---

## Sentinel

**File**: `sentinel.policy.yaml`
**Services**: sentinel

| Policy ID | Description | Agents |
| --------- | ----------- | ------ |
| AZ-SNTL-001 | **[required]** Deploy Microsoft Sentinel on a dedicated Log Analytics workspace with onboarding state enabled<br /><br />NEVER: Never deploy Sentinel on a shared operational Log Analytics workspace — use a dedicated security workspace<br />NEVER: Never set retention below 90 days for Sentinel workspaces<br />NEVER: Never disable the Fusion alert rule — it is the primary ML-based threat detection mechanism<br />NEVER: Never hardcode tenant IDs in data connector configurations<br />NEVER: Never grant Microsoft Sentinel Contributor to analysts — use Responder for incident management | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-SNTL-002 | **[required]** Enable core data connectors for Azure Activity, Entra ID, and Defender for Cloud | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-SNTL-003 | **[required]** Enable the Fusion alert rule for ML-based multi-stage attack detection | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-SNTL-004 | **[recommended]** Configure automation rules for common incident response playbooks | `terraform-agent`, `bicep-agent`, `cloud-architect`, `security-reviewer` |
| AZ-SNTL-005 | **[recommended]** Set up workspace-level RBAC with Microsoft Sentinel-specific roles | `cloud-architect`, `security-reviewer` |

### Anti-Patterns

- **Don't**: Do not deploy Sentinel on a shared operational workspace
  **Instead**: Use a dedicated Log Analytics workspace for security monitoring with appropriate retention
- **Don't**: Do not disable built-in Fusion detection
  **Instead**: Keep Fusion enabled as it provides ML-based multi-stage attack correlation

<details><summary>References</summary>

- [Microsoft Sentinel documentation](https://learn.microsoft.com/azure/sentinel/overview)
- [Sentinel data connectors](https://learn.microsoft.com/azure/sentinel/connect-data-sources)

</details>

---
