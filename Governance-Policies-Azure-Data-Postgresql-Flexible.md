# Postgresql Flexible
Governance policies for Postgresql Flexible

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| PostgreSQL Flexible Server with Entra auth and VNet integration | Production PostgreSQL with Entra-only auth, VNet integration, HA, and diagnostics |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not expose PostgreSQL to the public internet | Use VNet integration with delegated subnet or private endpoints |
| Do not use password authentication when Entra auth is available | Set passwordAuth to Disabled and use Entra authentication |

### References

- [PostgreSQL Flexible Server documentation](https://learn.microsoft.com/azure/postgresql/flexible-server/overview)
- [Entra authentication for PostgreSQL](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-azure-ad-authentication)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-PG-001](#AZ-PG-001)</span> | Required | Deploy PostgreSQL Flexible Server with Microsoft Entra authentication, VNet integration, and TLS 1.2 |
| <span style="text-wrap:nowrap;">[AZ-PG-002](#AZ-PG-002)</span> | Required | Configure Entra admin for PostgreSQL Flexible Server |
| <span style="text-wrap:nowrap;">[AZ-PG-003](#AZ-PG-003)</span> | Required | Enable diagnostic settings for PostgreSQL audit and slow query logs |
| <span style="text-wrap:nowrap;">[AZ-PG-004](#AZ-PG-004)</span> | Recommended | Enable zone-redundant high availability for production databases |

<hr />

## AZ-PG-001
Deploy PostgreSQL Flexible Server with Microsoft Entra authentication, VNet integration, and TLS 1.2

**Severity:** Required  
**Rationale:** Entra auth centralizes identity; VNet integration eliminates public exposure; TLS 1.2 prevents downgrade attacks  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks/subnets</span> | <span style="text-wrap:nowrap;">snet-postgresql</span> | Delegated subnet with Microsoft.DBforPostgreSQL/flexibleServers service delegation |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.postgres.database.azure.com</span> | Private DNS zone for PostgreSQL Flexible Server VNet-integrated name resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones/virtualNetworkLinks</span> | <span style="text-wrap:nowrap;">link-pg-dns</span> | VNet link connecting the PostgreSQL private DNS zone to the virtual network |
| <span style="text-wrap:nowrap;">Microsoft.DBforPostgreSQL/flexibleServers/administrators</span> | <span style="text-wrap:nowrap;">entra-admin</span> | Entra ID admin assignment enabling Azure AD authentication on the server |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-postgresql</span> | Diagnostic settings routing PostgreSQL logs to Log Analytics |

<hr />

## AZ-PG-002
Configure Entra admin for PostgreSQL Flexible Server

**Severity:** Required  
**Rationale:** Entra admin is required for Entra authentication to function  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.DBforPostgreSQL/flexibleServers</span> | <span style="text-wrap:nowrap;">pg-server</span> | Parent PostgreSQL server with activeDirectoryAuth enabled in authConfig |

<hr />

## AZ-PG-003
Enable diagnostic settings for PostgreSQL audit and slow query logs

**Severity:** Required  
**Rationale:** PostgreSQL logs track queries, connections, and errors for troubleshooting and compliance  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for PostgreSQL diagnostic logs |

<hr />

## AZ-PG-004
Enable zone-redundant high availability for production databases

**Severity:** Recommended  
**Rationale:** Zone-redundant HA provides automatic failover with near-zero data loss across zones  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />
