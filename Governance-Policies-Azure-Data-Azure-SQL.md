# Azure SQL
Governance policies for Azure Sql

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| SQL Server with AAD-only auth and private endpoint | Complete SQL Server deployment with Entra-only authentication, TDE, threat protection, private endpoint, and diagnostics |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use SQL authentication with username/password | Use Microsoft Entra (Azure AD) authentication with managed identity |
| Do not set firewall rule 0.0.0.0-255.255.255.255 | Use private endpoints for all connectivity |
| Do not put administrators inline in the server body | Create Microsoft.Sql/servers/administrators and Microsoft.Sql/servers/azureADOnlyAuthentications as separate child resources |
| Do not use SQL DB Contributor role for application data access | Use T-SQL contained users: CREATE USER [app-identity] FROM EXTERNAL PROVIDER |

### References

- [SQL Database security best practices](https://learn.microsoft.com/azure/azure-sql/database/security-best-practice)
- [Azure SQL private endpoints](https://learn.microsoft.com/azure/azure-sql/database/private-endpoint-overview)
- [AAD-only authentication](https://learn.microsoft.com/azure/azure-sql/database/authentication-azure-ad-only-authentication)
- [WAF: Azure SQL Database service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-sql-database)
- [SQL Database auditing](https://learn.microsoft.com/azure/azure-sql/database/auditing-overview)
- [SQL vulnerability assessment](https://learn.microsoft.com/azure/azure-sql/database/sql-vulnerability-assessment)
- [SQL Database failover groups](https://learn.microsoft.com/azure/azure-sql/database/auto-failover-group-overview)

<hr />

### Checks (11)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-SQL-001](#AZ-SQL-001)</span> | Required | Create SQL Server with AAD-only authentication via separate child resources |
| <span style="text-wrap:nowrap;">[AZ-SQL-002](#AZ-SQL-002)</span> | Required | Create SQL Database with appropriate SKU and settings |
| <span style="text-wrap:nowrap;">[AZ-SQL-003](#AZ-SQL-003)</span> | Required | Enable Transparent Data Encryption (TDE) on every database |
| <span style="text-wrap:nowrap;">[AZ-SQL-004](#AZ-SQL-004)</span> | Required | Enable Advanced Threat Protection on the SQL Server |
| <span style="text-wrap:nowrap;">[AZ-SQL-005](#AZ-SQL-005)</span> | Required | Disable public network access and enforce TLS 1.2 minimum |
| <span style="text-wrap:nowrap;">[AZ-SQL-006](#AZ-SQL-006)</span> | Required | Enable diagnostic settings to Log Analytics workspace |
| <span style="text-wrap:nowrap;">[AZ-SQL-007](#AZ-SQL-007)</span> | Recommended | Use serverless tier (GP_S_Gen5) for POC and dev/test workloads |
| <span style="text-wrap:nowrap;">[AZ-SQL-008](#AZ-SQL-008)</span> | Required | Enable SQL Database auditing on the logical server |
| <span style="text-wrap:nowrap;">[AZ-SQL-009](#AZ-SQL-009)</span> | Recommended | Enable SQL Vulnerability Assessment on the SQL Server |
| <span style="text-wrap:nowrap;">[AZ-SQL-010](#AZ-SQL-010)</span> | Recommended | Configure zone redundancy for Business Critical or Premium tier databases |
| <span style="text-wrap:nowrap;">[AZ-SQL-011](#AZ-SQL-011)</span> | Recommended | Use failover groups for automatic geo-failover of critical databases |

<hr />

## AZ-SQL-001
Create SQL Server with AAD-only authentication via separate child resources

**Severity:** Required  
**Rationale:** Centralised identity management via Entra ID; SQL auth passwords are a security liability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## AZ-SQL-002
Create SQL Database with appropriate SKU and settings

**Severity:** Required  
**Rationale:** Databases must be created as child resources of the server with explicit SKU configuration  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## AZ-SQL-003
Enable Transparent Data Encryption (TDE) on every database

**Severity:** Required  
**Rationale:** Data-at-rest encryption is a baseline security requirement  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## AZ-SQL-004
Enable Advanced Threat Protection on the SQL Server

**Severity:** Required  
**Rationale:** Detects anomalous database activities indicating potential security threats  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## AZ-SQL-005
Disable public network access and enforce TLS 1.2 minimum

**Severity:** Required  
**Rationale:** Prevents direct internet access; all connections must traverse private endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-sql</span> | Private endpoint for SQL Server — required when publicNetworkAccess is Disabled |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones/virtualNetworkLinks</span> | <span style="text-wrap:nowrap;">privatelink.database.windows.net</span> | Private DNS zone for SQL Server private endpoint resolution |

<hr />

## AZ-SQL-006
Enable diagnostic settings to Log Analytics workspace

**Severity:** Required  
**Rationale:** Audit trail for access, query performance, and security events  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Sql/servers/databases

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-sql</span> | Diagnostic settings for SQL Database to Log Analytics |

<hr />

## AZ-SQL-007
Use serverless tier (GP_S_Gen5) for POC and dev/test workloads

**Severity:** Recommended  
**Rationale:** Auto-pause reduces costs for intermittent usage patterns  
**Agents:** `cloud-architect, cost-analyst, terraform-agent, bicep-agent`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## AZ-SQL-008
Enable SQL Database auditing on the logical server

**Severity:** Required  
**Rationale:** WAF Security: Auditing tracks database events and writes them to an audit log, maintaining regulatory compliance and providing insight into database activity  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## AZ-SQL-009
Enable SQL Vulnerability Assessment on the SQL Server

**Severity:** Recommended  
**Rationale:** WAF Security: Built-in service that identifies, tracks, and helps remediate potential database vulnerabilities with actionable remediation scripts  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## AZ-SQL-010
Configure zone redundancy for Business Critical or Premium tier databases

**Severity:** Recommended  
**Rationale:** WAF Reliability: Zone-redundant availability distributes compute and storage across availability zones, maintaining operations during zone failures  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## AZ-SQL-011
Use failover groups for automatic geo-failover of critical databases

**Severity:** Recommended  
**Rationale:** WAF Reliability: Failover groups automate failover from primary to secondary with read-write and read-only listener endpoints that remain unchanged during geo-failovers  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Sql/servers/databases

<hr />
