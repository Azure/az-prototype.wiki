# Azure Storage Policies

**1 services, 8 rules**

---

## Storage Account

**File**: `storage-account.policy.yaml`
**Services**: storage

### Rules

| ID | Severity | Description |
|-----|----------|-------------|
| ST-001 | required | Create Storage Account with shared key disabled, public blob access disabled, TLS 1.2, HTTPS-only, and public network access disabled |
| ST-002 | recommended | Enable blob versioning and soft delete for data protection |
| ST-003 | recommended | Enable diagnostic settings to Log Analytics workspace |
| ST-004 | recommended | Configure lifecycle management policies for cost optimization |
| ST-005 | recommended | Configure zone-redundant or geo-zone-redundant storage replication |
| ST-006 | recommended | Enable point-in-time restore for block blob data protection |
| ST-007 | recommended | Apply an Azure Resource Manager lock on the storage account |
| ST-008 | recommended | Enable immutability policies for compliance-critical blob data |

**ST-001 Prohibitions:**
- NEVER set allowSharedKeyAccess to true — all access must use Entra RBAC
- NEVER set allowBlobPublicAccess to true for internal data
- NEVER set minimumTlsVersion below TLS1_2
- NEVER set supportsHttpsTrafficOnly to false
- NEVER set publicNetworkAccess to Enabled
- NEVER use account keys or shared access signatures (SAS) for application access — use managed identity with RBAC

### Anti-Patterns

- **Don't**: Do not use shared key or account key for application access
  **Instead**: Use managed identity with Storage Blob Data Contributor role
- **Don't**: Do not enable public blob access for internal data
  **Instead**: Disable public access and use private endpoints with managed identity
- **Don't**: Do not use SAS tokens for long-lived access
  **Instead**: Use managed identity RBAC for application access; use user delegation SAS only for short-lived anonymous access

### References

- [Storage security recommendations](https://learn.microsoft.com/azure/storage/blobs/security-recommendations)
- [Storage account overview](https://learn.microsoft.com/azure/storage/common/storage-account-overview)
- [Storage private endpoints](https://learn.microsoft.com/azure/storage/common/storage-private-endpoints)
- [WAF: Azure Blob Storage service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-blob-storage)
- [Blob data protection overview](https://learn.microsoft.com/azure/storage/blobs/data-protection-overview)
- [Immutable storage for blobs](https://learn.microsoft.com/azure/storage/blobs/immutable-storage-overview)

---
