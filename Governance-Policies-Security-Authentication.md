# Authentication
Governance policies for Authentication

**Domain:** `security`

### Patterns

| Name | Description |
| ---- | ----------- |
| Managed identity for service-to-service | Use managed identity to avoid storing credentials |
| Key Vault for external secrets | Store third-party API keys or connection strings in Key Vault |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not embed API keys or passwords in application source code | Use managed identity for Azure services or Key Vault for external secrets |
| Do not assign Owner or Contributor roles at subscription or resource group scope | Use the most specific built-in role at the narrowest scope possible |

### References

- [Azure RBAC best practices](https://learn.microsoft.com/azure/role-based-access-control/best-practices)
- [DefaultAzureCredential overview](https://learn.microsoft.com/python/api/azure-identity/azure.identity.defaultazurecredential)

<hr />

### Checks (15)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-001](#WAF-SEC-AUTH-001)</span> | Required | Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-001](#WAF-SEC-AUTH-001)</span> | Required | Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-001](#WAF-SEC-AUTH-001)</span> | Required | Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-001](#WAF-SEC-AUTH-001)</span> | Required | Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-001](#WAF-SEC-AUTH-001)</span> | Required | Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-002](#WAF-SEC-AUTH-002)</span> | Recommended | Assign least-privilege RBAC roles for all service principals and user accounts |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-002](#WAF-SEC-AUTH-002)</span> | Recommended | Assign least-privilege RBAC roles for all service principals and user accounts |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-002](#WAF-SEC-AUTH-002)</span> | Recommended | Assign least-privilege RBAC roles for all service principals and user accounts |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-002](#WAF-SEC-AUTH-002)</span> | Recommended | Assign least-privilege RBAC roles for all service principals and user accounts |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-002](#WAF-SEC-AUTH-002)</span> | Recommended | Assign least-privilege RBAC roles for all service principals and user accounts |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-003](#WAF-SEC-AUTH-003)</span> | Recommended | Prefer app registrations with scoped permissions over shared API keys for client authentication |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-003](#WAF-SEC-AUTH-003)</span> | Recommended | Prefer app registrations with scoped permissions over shared API keys for client authentication |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-003](#WAF-SEC-AUTH-003)</span> | Recommended | Prefer app registrations with scoped permissions over shared API keys for client authentication |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-003](#WAF-SEC-AUTH-003)</span> | Recommended | Prefer app registrations with scoped permissions over shared API keys for client authentication |
| <span style="text-wrap:nowrap;">[WAF-SEC-AUTH-003](#WAF-SEC-AUTH-003)</span> | Recommended | Prefer app registrations with scoped permissions over shared API keys for client authentication |

<hr />

## WAF-SEC-AUTH-001
Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables

**Severity:** Required  
**Rationale:** Hardcoded secrets leak through source control, logs, and error messages  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-SEC-AUTH-001
Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables

**Severity:** Required  
**Rationale:** Hardcoded secrets leak through source control, logs, and error messages  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-SEC-AUTH-001
Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables

**Severity:** Required  
**Rationale:** Hardcoded secrets leak through source control, logs, and error messages  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.ApiManagement/service

<hr />

## WAF-SEC-AUTH-001
Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables

**Severity:** Required  
**Rationale:** Hardcoded secrets leak through source control, logs, and error messages  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-SEC-AUTH-001
Never hardcode credentials, API keys, or secrets in source code, config files, or environment variables

**Severity:** Required  
**Rationale:** Hardcoded secrets leak through source control, logs, and error messages  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-SEC-AUTH-002
Assign least-privilege RBAC roles for all service principals and user accounts

**Severity:** Recommended  
**Rationale:** Principle of least privilege limits blast radius of compromised credentials  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-SEC-AUTH-002
Assign least-privilege RBAC roles for all service principals and user accounts

**Severity:** Recommended  
**Rationale:** Principle of least privilege limits blast radius of compromised credentials  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-SEC-AUTH-002
Assign least-privilege RBAC roles for all service principals and user accounts

**Severity:** Recommended  
**Rationale:** Principle of least privilege limits blast radius of compromised credentials  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.ApiManagement/service

<hr />

## WAF-SEC-AUTH-002
Assign least-privilege RBAC roles for all service principals and user accounts

**Severity:** Recommended  
**Rationale:** Principle of least privilege limits blast radius of compromised credentials  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-SEC-AUTH-002
Assign least-privilege RBAC roles for all service principals and user accounts

**Severity:** Recommended  
**Rationale:** Principle of least privilege limits blast radius of compromised credentials  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, biz-analyst`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-SEC-AUTH-003
Prefer app registrations with scoped permissions over shared API keys for client authentication

**Severity:** Recommended  
**Rationale:** App registrations support scoped permissions, token expiry, and audit logging  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-SEC-AUTH-003
Prefer app registrations with scoped permissions over shared API keys for client authentication

**Severity:** Recommended  
**Rationale:** App registrations support scoped permissions, token expiry, and audit logging  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-SEC-AUTH-003
Prefer app registrations with scoped permissions over shared API keys for client authentication

**Severity:** Recommended  
**Rationale:** App registrations support scoped permissions, token expiry, and audit logging  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- Microsoft.ApiManagement/service

<hr />

## WAF-SEC-AUTH-003
Prefer app registrations with scoped permissions over shared API keys for client authentication

**Severity:** Recommended  
**Rationale:** App registrations support scoped permissions, token expiry, and audit logging  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-SEC-AUTH-003
Prefer app registrations with scoped permissions over shared API keys for client authentication

**Severity:** Recommended  
**Rationale:** App registrations support scoped permissions, token expiry, and audit logging  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, biz-analyst`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />
