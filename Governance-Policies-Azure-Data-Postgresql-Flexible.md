# Postgresql Flexible
Governance policies for Postgresql Flexible

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>PostgreSQL Flexible Server with Entra auth and VNet integration</td><td>Production PostgreSQL with Entra-only auth, VNet integration, HA, and diagnostics</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not expose PostgreSQL to the public internet</td><td>Use VNet integration with delegated subnet or private endpoints</td></tr>
<tr><td>Do not use password authentication when Entra auth is available</td><td>Set passwordAuth to Disabled and use Entra authentication</td></tr>
</tbody>
</table>

### References

- [PostgreSQL Flexible Server documentation](https://learn.microsoft.com/azure/postgresql/flexible-server/overview)
- [Entra authentication for PostgreSQL](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-azure-ad-authentication)

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-PG-001">AZ-PG-001</a></td><td>Required</td><td>Deploy PostgreSQL Flexible Server with Microsoft Entra authentication, VNet integration, and TLS 1.2</td></tr>
<tr><td><a href="#AZ-PG-002">AZ-PG-002</a></td><td>Required</td><td>Configure Entra admin for PostgreSQL Flexible Server</td></tr>
<tr><td><a href="#AZ-PG-003">AZ-PG-003</a></td><td>Required</td><td>Enable diagnostic settings for PostgreSQL audit and slow query logs</td></tr>
<tr><td><a href="#AZ-PG-004">AZ-PG-004</a></td><td>Recommended</td><td>Enable zone-redundant high availability for production databases</td></tr>
</tbody>
</table>

<hr />

## AZ-PG-001
Deploy PostgreSQL Flexible Server with Microsoft Entra authentication, VNet integration, and TLS 1.2

**Severity:** Required  
**Rationale:** Entra auth centralizes identity; VNet integration eliminates public exposure; TLS 1.2 prevents downgrade attacks  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/virtualNetworks/subnets</td><td>snet-postgresql</td><td>Delegated subnet with Microsoft.DBforPostgreSQL/flexibleServers service delegation</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.postgres.database.azure.com</td><td>Private DNS zone for PostgreSQL Flexible Server VNet-integrated name resolution</td></tr>
<tr><td>Microsoft.Network/privateDnsZones/virtualNetworkLinks</td><td>link-pg-dns</td><td>VNet link connecting the PostgreSQL private DNS zone to the virtual network</td></tr>
<tr><td>Microsoft.DBforPostgreSQL/flexibleServers/administrators</td><td>entra-admin</td><td>Entra ID admin assignment enabling Azure AD authentication on the server</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-postgresql</td><td>Diagnostic settings routing PostgreSQL logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-PG-002
Configure Entra admin for PostgreSQL Flexible Server

**Severity:** Required  
**Rationale:** Entra admin is required for Entra authentication to function  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.DBforPostgreSQL/flexibleServers</td><td>pg-server</td><td>Parent PostgreSQL server with activeDirectoryAuth enabled in authConfig</td></tr>
</tbody>
</table>

<hr />

## AZ-PG-003
Enable diagnostic settings for PostgreSQL audit and slow query logs

**Severity:** Required  
**Rationale:** PostgreSQL logs track queries, connections, and errors for troubleshooting and compliance  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for PostgreSQL diagnostic logs</td></tr>
</tbody>
</table>

<hr />

## AZ-PG-004
Enable zone-redundant high availability for production databases

**Severity:** Recommended  
**Rationale:** Zone-redundant HA provides automatic failover with near-zero data loss across zones  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />
