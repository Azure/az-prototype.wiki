# Mysql Flexible
Governance policies for Mysql Flexible

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| MySQL Flexible Server with VNet integration and HA | Production MySQL with zone-redundant HA, VNet integration, and audit logging |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not expose MySQL to the public internet | Use VNet integration with delegated subnet or private endpoints |
| Do not store database passwords in plain text | Use Key Vault references for administratorLoginPassword |

### References

- [MySQL Flexible Server documentation](https://learn.microsoft.com/azure/mysql/flexible-server/overview)
- [MySQL Flexible Server networking](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-networking)

<hr />

### Checks (4)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-MYSQL-001](#AZ-MYSQL-001)</span> | Required | Deploy MySQL Flexible Server with Microsoft Entra authentication and TLS 1.2 enforcement |
| <span style="text-wrap:nowrap;">[AZ-MYSQL-002](#AZ-MYSQL-002)</span> | Required | Enforce TLS 1.2 via server configuration parameters |
| <span style="text-wrap:nowrap;">[AZ-MYSQL-003](#AZ-MYSQL-003)</span> | Required | Enable audit logging for MySQL Flexible Server |
| <span style="text-wrap:nowrap;">[AZ-MYSQL-004](#AZ-MYSQL-004)</span> | Recommended | Enable zone-redundant high availability for production |

<hr />

## AZ-MYSQL-001
Deploy MySQL Flexible Server with Microsoft Entra authentication and TLS 1.2 enforcement

**Severity:** Required  
**Rationale:** Entra auth eliminates password management; TLS 1.2 prevents protocol downgrade attacks  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforMySQL/flexibleServers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/virtualNetworks/subnets</span> | <span style="text-wrap:nowrap;">snet-mysql</span> | Delegated subnet with Microsoft.DBforMySQL/flexibleServers service delegation |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.mysql.database.azure.com</span> | Private DNS zone for MySQL Flexible Server VNet-integrated name resolution |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones/virtualNetworkLinks</span> | <span style="text-wrap:nowrap;">link-mysql-dns</span> | VNet link connecting the MySQL private DNS zone to the virtual network |
| <span style="text-wrap:nowrap;">Microsoft.DBforMySQL/flexibleServers/configurations</span> | <span style="text-wrap:nowrap;">tls_version</span> | Server configuration enforcing TLS 1.2 and audit log settings |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-mysql</span> | Diagnostic settings routing MySQL audit and slow query logs to Log Analytics |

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

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for MySQL audit logs |

<hr />

## AZ-MYSQL-004
Enable zone-redundant high availability for production

**Severity:** Recommended  
**Rationale:** Zone-redundant HA provides automatic failover across availability zones  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforMySQL/flexibleServers

<hr />
