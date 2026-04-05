# Azure SQL
Governance policies for Azure Sql

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>SQL Server with AAD-only auth and private endpoint</td><td>Complete SQL Server deployment with Entra-only authentication, TDE, threat protection, private endpoint, and diagnostics</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use SQL authentication with username/password</td><td>Use Microsoft Entra (Azure AD) authentication with managed identity</td></tr>
<tr><td>Do not set firewall rule 0.0.0.0-255.255.255.255</td><td>Use private endpoints for all connectivity</td></tr>
<tr><td>Do not put administrators inline in the server body</td><td>Create Microsoft.Sql/servers/administrators and Microsoft.Sql/servers/azureADOnlyAuthentications as separate child resources</td></tr>
<tr><td>Do not use SQL DB Contributor role for application data access</td><td>Use T-SQL contained users: CREATE USER [app-identity] FROM EXTERNAL PROVIDER</td></tr>
</tbody>
</table>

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

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-SQL-001">AZ-SQL-001</a></td><td>Required</td><td>Create SQL Server with AAD-only authentication via separate child resources</td></tr>
<tr><td><a href="#AZ-SQL-002">AZ-SQL-002</a></td><td>Required</td><td>Create SQL Database with appropriate SKU and settings</td></tr>
<tr><td><a href="#AZ-SQL-003">AZ-SQL-003</a></td><td>Required</td><td>Enable Transparent Data Encryption (TDE) on every database</td></tr>
<tr><td><a href="#AZ-SQL-004">AZ-SQL-004</a></td><td>Required</td><td>Enable Advanced Threat Protection on the SQL Server</td></tr>
<tr><td><a href="#AZ-SQL-005">AZ-SQL-005</a></td><td>Required</td><td>Disable public network access and enforce TLS 1.2 minimum</td></tr>
<tr><td><a href="#AZ-SQL-006">AZ-SQL-006</a></td><td>Required</td><td>Enable diagnostic settings to Log Analytics workspace</td></tr>
<tr><td><a href="#AZ-SQL-007">AZ-SQL-007</a></td><td>Recommended</td><td>Use serverless tier (GP_S_Gen5) for POC and dev/test workloads</td></tr>
<tr><td><a href="#AZ-SQL-008">AZ-SQL-008</a></td><td>Required</td><td>Enable SQL Database auditing on the logical server</td></tr>
<tr><td><a href="#AZ-SQL-009">AZ-SQL-009</a></td><td>Recommended</td><td>Enable SQL Vulnerability Assessment on the SQL Server</td></tr>
<tr><td><a href="#AZ-SQL-010">AZ-SQL-010</a></td><td>Recommended</td><td>Configure zone redundancy for Business Critical or Premium tier databases</td></tr>
<tr><td><a href="#AZ-SQL-011">AZ-SQL-011</a></td><td>Recommended</td><td>Use failover groups for automatic geo-failover of critical databases</td></tr>
</tbody>
</table>

<hr />

## AZ-SQL-001
Create SQL Server with AAD-only authentication via separate child resources

**Severity:** Required  
**Rationale:** Centralised identity management via Entra ID; SQL auth passwords are a security liability  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers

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

- Microsoft.Sql/servers

<hr />

## AZ-SQL-005
Disable public network access and enforce TLS 1.2 minimum

**Severity:** Required  
**Rationale:** Prevents direct internet access; all connections must traverse private endpoints  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-sql</td><td>Private endpoint for SQL Server — required when publicNetworkAccess is Disabled</td></tr>
<tr><td>Microsoft.Network/privateDnsZones/virtualNetworkLinks</td><td>privatelink.database.windows.net</td><td>Private DNS zone for SQL Server private endpoint resolution</td></tr>
</tbody>
</table>

<hr />

## AZ-SQL-006
Enable diagnostic settings to Log Analytics workspace

**Severity:** Required  
**Rationale:** Audit trail for access, query performance, and security events  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Sql/servers/databases

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-sql</td><td>Diagnostic settings for SQL Database to Log Analytics</td></tr>
</tbody>
</table>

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

- Microsoft.Sql/servers

<hr />

## AZ-SQL-009
Enable SQL Vulnerability Assessment on the SQL Server

**Severity:** Recommended  
**Rationale:** WAF Security: Built-in service that identifies, tracks, and helps remediate potential database vulnerabilities with actionable remediation scripts  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.Sql/servers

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

- Microsoft.Sql/servers

<hr />
