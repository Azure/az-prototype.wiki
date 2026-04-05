# Data Protection
Governance policies for Data Protection

**Domain:** `security`

### Patterns

| Name | Description |
| ---- | ----------- |
| Key Vault reference in Container Apps | Reference a Key Vault secret from Container App environment variable |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not hardcode secrets, API keys, or connection strings in application code or config files | Use Key Vault references or managed identity for credential-free access |
| Do not disable TDE or encryption at rest on any data service | Leave default encryption settings enabled; use customer-managed keys only if required |

### References

- [Azure encryption at rest overview](https://learn.microsoft.com/azure/security/fundamentals/encryption-atrest)
- [Key Vault references for App Service](https://learn.microsoft.com/azure/app-service/app-service-key-vault-references)

<hr />

### Checks (16)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-001](#WAF-SEC-DP-001)</span> | Required | Enable encryption at rest for all data services (TDE, SSE, or service-managed keys) |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-001](#WAF-SEC-DP-001)</span> | Required | Enable encryption at rest for all data services (TDE, SSE, or service-managed keys) |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-001](#WAF-SEC-DP-001)</span> | Required | Enable encryption at rest for all data services (TDE, SSE, or service-managed keys) |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-001](#WAF-SEC-DP-001)</span> | Required | Enable encryption at rest for all data services (TDE, SSE, or service-managed keys) |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-002](#WAF-SEC-DP-002)</span> | Required | Enforce TLS 1.2+ for all data-in-transit connections |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-002](#WAF-SEC-DP-002)</span> | Required | Enforce TLS 1.2+ for all data-in-transit connections |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-002](#WAF-SEC-DP-002)</span> | Required | Enforce TLS 1.2+ for all data-in-transit connections |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-002](#WAF-SEC-DP-002)</span> | Required | Enforce TLS 1.2+ for all data-in-transit connections |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-003](#WAF-SEC-DP-003)</span> | Recommended | Store application secrets and connection configuration in Azure Key Vault, not in code or environment variables |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-003](#WAF-SEC-DP-003)</span> | Recommended | Store application secrets and connection configuration in Azure Key Vault, not in code or environment variables |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-003](#WAF-SEC-DP-003)</span> | Recommended | Store application secrets and connection configuration in Azure Key Vault, not in code or environment variables |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-003](#WAF-SEC-DP-003)</span> | Recommended | Store application secrets and connection configuration in Azure Key Vault, not in code or environment variables |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-004](#WAF-SEC-DP-004)</span> | Recommended | Use Azure Key Vault references in App Service and Container Apps configuration instead of plaintext secrets |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-004](#WAF-SEC-DP-004)</span> | Recommended | Use Azure Key Vault references in App Service and Container Apps configuration instead of plaintext secrets |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-004](#WAF-SEC-DP-004)</span> | Recommended | Use Azure Key Vault references in App Service and Container Apps configuration instead of plaintext secrets |
| <span style="text-wrap:nowrap;">[WAF-SEC-DP-004](#WAF-SEC-DP-004)</span> | Recommended | Use Azure Key Vault references in App Service and Container Apps configuration instead of plaintext secrets |

<hr />

## WAF-SEC-DP-001
Enable encryption at rest for all data services (TDE, SSE, or service-managed keys)

**Severity:** Required  
**Rationale:** Encryption at rest is enabled by default on most Azure services; ensure it is not disabled  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-SEC-DP-001
Enable encryption at rest for all data services (TDE, SSE, or service-managed keys)

**Severity:** Required  
**Rationale:** Encryption at rest is enabled by default on most Azure services; ensure it is not disabled  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-SEC-DP-001
Enable encryption at rest for all data services (TDE, SSE, or service-managed keys)

**Severity:** Required  
**Rationale:** Encryption at rest is enabled by default on most Azure services; ensure it is not disabled  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- TODO:storage

<hr />

## WAF-SEC-DP-001
Enable encryption at rest for all data services (TDE, SSE, or service-managed keys)

**Severity:** Required  
**Rationale:** Encryption at rest is enabled by default on most Azure services; ensure it is not disabled  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-SEC-DP-002
Enforce TLS 1.2+ for all data-in-transit connections

**Severity:** Required  
**Rationale:** Older TLS versions have known vulnerabilities  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-SEC-DP-002
Enforce TLS 1.2+ for all data-in-transit connections

**Severity:** Required  
**Rationale:** Older TLS versions have known vulnerabilities  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-SEC-DP-002
Enforce TLS 1.2+ for all data-in-transit connections

**Severity:** Required  
**Rationale:** Older TLS versions have known vulnerabilities  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- TODO:storage

<hr />

## WAF-SEC-DP-002
Enforce TLS 1.2+ for all data-in-transit connections

**Severity:** Required  
**Rationale:** Older TLS versions have known vulnerabilities  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-SEC-DP-003
Store application secrets and connection configuration in Azure Key Vault, not in code or environment variables

**Severity:** Recommended  
**Rationale:** Key Vault provides auditing, rotation support, and access control for secrets  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-SEC-DP-003
Store application secrets and connection configuration in Azure Key Vault, not in code or environment variables

**Severity:** Recommended  
**Rationale:** Key Vault provides auditing, rotation support, and access control for secrets  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-SEC-DP-003
Store application secrets and connection configuration in Azure Key Vault, not in code or environment variables

**Severity:** Recommended  
**Rationale:** Key Vault provides auditing, rotation support, and access control for secrets  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- TODO:storage

<hr />

## WAF-SEC-DP-003
Store application secrets and connection configuration in Azure Key Vault, not in code or environment variables

**Severity:** Recommended  
**Rationale:** Key Vault provides auditing, rotation support, and access control for secrets  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-SEC-DP-004
Use Azure Key Vault references in App Service and Container Apps configuration instead of plaintext secrets

**Severity:** Recommended  
**Rationale:** Key Vault references are resolved at runtime, avoiding secret sprawl  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-SEC-DP-004
Use Azure Key Vault references in App Service and Container Apps configuration instead of plaintext secrets

**Severity:** Recommended  
**Rationale:** Key Vault references are resolved at runtime, avoiding secret sprawl  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-SEC-DP-004
Use Azure Key Vault references in App Service and Container Apps configuration instead of plaintext secrets

**Severity:** Recommended  
**Rationale:** Key Vault references are resolved at runtime, avoiding secret sprawl  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- TODO:storage

<hr />

## WAF-SEC-DP-004
Use Azure Key Vault references in App Service and Container Apps configuration instead of plaintext secrets

**Severity:** Recommended  
**Rationale:** Key Vault references are resolved at runtime, avoiding secret sprawl  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.KeyVault/vaults

<hr />
