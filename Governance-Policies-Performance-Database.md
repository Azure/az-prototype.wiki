# Database
Governance policies for Database Optimization

**Domain:** `performance`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Database performance baseline</td><td>Enable diagnostics on all databases, create indexes for primary queries in deploy.sh, configure connection pooling, and set up read replicas for production</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use SELECT * in application queries</td><td>Select only required columns and use covering indexes with INCLUDE</td></tr>
<tr><td>Do not use cross-partition queries in Cosmos DB for common operations</td><td>Design partition keys to align with primary query patterns; use point reads where possible</td></tr>
<tr><td>Do not create database connections in a loop</td><td>Use connection pooling with Min/Max Pool Size configured in the connection string</td></tr>
<tr><td>Do not skip indexing for known query patterns</td><td>Create nonclustered indexes with INCLUDE columns for all primary query patterns in deploy.sh</td></tr>
</tbody>
</table>

### References

- [SQL Database performance monitoring](https://learn.microsoft.com/azure/azure-sql/database/monitor-tune-overview)
- [Cosmos DB partition key design](https://learn.microsoft.com/azure/cosmos-db/partitioning-overview)
- [PostgreSQL performance tuning](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-query-performance-insight)
- [SQL indexing best practices](https://learn.microsoft.com/sql/relational-databases/indexes/indexes)
- [Azure SQL read scale-out](https://learn.microsoft.com/azure/azure-sql/database/read-scale-out)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-PERF-DB-001">WAF-PERF-DB-001</a></td><td>Required</td><td>Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns</td></tr>
<tr><td><a href="#WAF-PERF-DB-002">WAF-PERF-DB-002</a></td><td>Required</td><td>Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns</td></tr>
<tr><td><a href="#WAF-PERF-DB-003">WAF-PERF-DB-003</a></td><td>Required</td><td>Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL</td></tr>
<tr><td><a href="#WAF-PERF-DB-004">WAF-PERF-DB-004</a></td><td>Recommended</td><td>Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary</td></tr>
<tr><td><a href="#WAF-PERF-DB-005">WAF-PERF-DB-005</a></td><td>Required</td><td>Enable Query Performance Insight and diagnostic settings for database performance monitoring</td></tr>
</tbody>
</table>

<hr />

## WAF-PERF-DB-001
Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns

**Severity:** Required  
**Rationale:** Missing indexes cause full table scans; proper indexing can improve query performance by 100-1000x. Indexes are created post-deployment via T-SQL  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Cache/redis

<hr />

## WAF-PERF-DB-002
Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns

**Severity:** Required  
**Rationale:** Partition key choice is the single most important Cosmos DB design decision; bad keys cause hot partitions, throttling, and cross-partition queries  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Cache/redis

<hr />

## WAF-PERF-DB-003
Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL

**Severity:** Required  
**Rationale:** Connection creation takes 20-100ms; pooling reuses connections, reducing latency and preventing connection exhaustion under load  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Cache/redis

<hr />

## WAF-PERF-DB-004
Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary

**Severity:** Recommended  
**Rationale:** Read replicas handle 50-80% of typical application traffic (reads); offloading reduces primary load and improves read latency  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Cache/redis

<hr />

## WAF-PERF-DB-005
Enable Query Performance Insight and diagnostic settings for database performance monitoring

**Severity:** Required  
**Rationale:** Without query monitoring, slow queries go undetected until they cause user-visible performance degradation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Cache/redis

<hr />
