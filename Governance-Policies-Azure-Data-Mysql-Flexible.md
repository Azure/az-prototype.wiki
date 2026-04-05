# Mysql Flexible
Governance policies for Mysql Flexible

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>MySQL Flexible Server with VNet integration and HA</td><td>Production MySQL with zone-redundant HA, VNet integration, and audit logging</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not expose MySQL to the public internet</td><td>Use VNet integration with delegated subnet or private endpoints</td></tr>
<tr><td>Do not store database passwords in plain text</td><td>Use Key Vault references for administratorLoginPassword</td></tr>
</tbody>
</table>

### References

- [MySQL Flexible Server documentation](https://learn.microsoft.com/azure/mysql/flexible-server/overview)
- [MySQL Flexible Server networking](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-networking)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-MYSQL-001">AZ-MYSQL-001</a></td><td>Required</td><td>Deploy MySQL Flexible Server with Microsoft Entra authentication and TLS 1.2 enforcement</td></tr>
<tr><td><a href="#AZ-MYSQL-002">AZ-MYSQL-002</a></td><td>Required</td><td>Enforce TLS 1.2 via server configuration parameters</td></tr>
<tr><td><a href="#AZ-MYSQL-003">AZ-MYSQL-003</a></td><td>Required</td><td>Enable audit logging for MySQL Flexible Server</td></tr>
<tr><td><a href="#AZ-MYSQL-004">AZ-MYSQL-004</a></td><td>Recommended</td><td>Enable zone-redundant high availability for production</td></tr>
</tbody>
</table>

<hr />

## AZ-MYSQL-001
Deploy MySQL Flexible Server with Microsoft Entra authentication and TLS 1.2 enforcement

**Severity:** Required  
**Rationale:** Entra auth eliminates password management; TLS 1.2 prevents protocol downgrade attacks  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforMySQL/flexibleServers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/virtualNetworks/subnets</td><td>snet-mysql</td><td>Delegated subnet with Microsoft.DBforMySQL/flexibleServers service delegation</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.mysql.database.azure.com</td><td>Private DNS zone for MySQL Flexible Server VNet-integrated name resolution</td></tr>
<tr><td>Microsoft.Network/privateDnsZones/virtualNetworkLinks</td><td>link-mysql-dns</td><td>VNet link connecting the MySQL private DNS zone to the virtual network</td></tr>
<tr><td>Microsoft.DBforMySQL/flexibleServers/configurations</td><td>tls_version</td><td>Server configuration enforcing TLS 1.2 and audit log settings</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-mysql</td><td>Diagnostic settings routing MySQL audit and slow query logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-MYSQL-002
Enforce TLS 1.2 via server configuration parameters

**Severity:** Required  
**Rationale:** TLS version enforcement must be set at the server parameter level in addition to network config  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforMySQL/flexibleServers

<hr />

## AZ-MYSQL-003
Enable audit logging for MySQL Flexible Server

**Severity:** Required  
**Rationale:** Audit logs track connection attempts, DDL changes, and DML operations for compliance  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.DBforMySQL/flexibleServers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for MySQL audit logs</td></tr>
</tbody>
</table>

<hr />

## AZ-MYSQL-004
Enable zone-redundant high availability for production

**Severity:** Recommended  
**Rationale:** Zone-redundant HA provides automatic failover across availability zones  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforMySQL/flexibleServers

<hr />
