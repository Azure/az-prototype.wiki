# Database Optimization
Governance policies for Database Optimization

**Domain:** `performance`

### Patterns

| Name | Description |
| ---- | ----------- |
| Database performance baseline | Enable diagnostics on all databases, create indexes for primary queries in deploy.sh, configure connection pooling, and set up read replicas for production |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use SELECT * in application queries | Select only required columns and use covering indexes with INCLUDE |
| Do not use cross-partition queries in Cosmos DB for common operations | Design partition keys to align with primary query patterns; use point reads where possible |
| Do not create database connections in a loop | Use connection pooling with Min/Max Pool Size configured in the connection string |
| Do not skip indexing for known query patterns | Create nonclustered indexes with INCLUDE columns for all primary query patterns in deploy.sh |

### References

- [SQL Database performance monitoring](https://learn.microsoft.com/azure/azure-sql/database/monitor-tune-overview)
- [Cosmos DB partition key design](https://learn.microsoft.com/azure/cosmos-db/partitioning-overview)
- [PostgreSQL performance tuning](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-query-performance-insight)
- [SQL indexing best practices](https://learn.microsoft.com/sql/relational-databases/indexes/indexes)
- [Azure SQL read scale-out](https://learn.microsoft.com/azure/azure-sql/database/read-scale-out)

<hr />

### Checks (20)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-001](#WAF-PERF-DB-001)</span> | Required | Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-001](#WAF-PERF-DB-001)</span> | Required | Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-001](#WAF-PERF-DB-001)</span> | Required | Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-001](#WAF-PERF-DB-001)</span> | Required | Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-002](#WAF-PERF-DB-002)</span> | Required | Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-002](#WAF-PERF-DB-002)</span> | Required | Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-002](#WAF-PERF-DB-002)</span> | Required | Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-002](#WAF-PERF-DB-002)</span> | Required | Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-003](#WAF-PERF-DB-003)</span> | Required | Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-003](#WAF-PERF-DB-003)</span> | Required | Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-003](#WAF-PERF-DB-003)</span> | Required | Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-003](#WAF-PERF-DB-003)</span> | Required | Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-004](#WAF-PERF-DB-004)</span> | Recommended | Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-004](#WAF-PERF-DB-004)</span> | Recommended | Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-004](#WAF-PERF-DB-004)</span> | Recommended | Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-004](#WAF-PERF-DB-004)</span> | Recommended | Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-005](#WAF-PERF-DB-005)</span> | Required | Enable Query Performance Insight and diagnostic settings for database performance monitoring |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-005](#WAF-PERF-DB-005)</span> | Required | Enable Query Performance Insight and diagnostic settings for database performance monitoring |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-005](#WAF-PERF-DB-005)</span> | Required | Enable Query Performance Insight and diagnostic settings for database performance monitoring |
| <span style="text-wrap:nowrap;">[WAF-PERF-DB-005](#WAF-PERF-DB-005)</span> | Required | Enable Query Performance Insight and diagnostic settings for database performance monitoring |

<hr />

## WAF-PERF-DB-001
Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns

**Severity:** Required  
**Rationale:** Missing indexes cause full table scans; proper indexing can improve query performance by 100-1000x. Indexes are created post-deployment via T-SQL  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-PERF-DB-001
Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns

**Severity:** Required  
**Rationale:** Missing indexes cause full table scans; proper indexing can improve query performance by 100-1000x. Indexes are created post-deployment via T-SQL  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-PERF-DB-001
Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns

**Severity:** Required  
**Rationale:** Missing indexes cause full table scans; proper indexing can improve query performance by 100-1000x. Indexes are created post-deployment via T-SQL  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-PERF-DB-001
Define SQL indexing strategy — create indexes in deploy.sh post-deployment script for primary query patterns

**Severity:** Required  
**Rationale:** Missing indexes cause full table scans; proper indexing can improve query performance by 100-1000x. Indexes are created post-deployment via T-SQL  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Cache/redis

<hr />

## WAF-PERF-DB-002
Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns

**Severity:** Required  
**Rationale:** Partition key choice is the single most important Cosmos DB design decision; bad keys cause hot partitions, throttling, and cross-partition queries  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-PERF-DB-002
Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns

**Severity:** Required  
**Rationale:** Partition key choice is the single most important Cosmos DB design decision; bad keys cause hot partitions, throttling, and cross-partition queries  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-PERF-DB-002
Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns

**Severity:** Required  
**Rationale:** Partition key choice is the single most important Cosmos DB design decision; bad keys cause hot partitions, throttling, and cross-partition queries  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-PERF-DB-002
Design Cosmos DB partition keys based on query patterns — use high-cardinality fields that align with read and write access patterns

**Severity:** Required  
**Rationale:** Partition key choice is the single most important Cosmos DB design decision; bad keys cause hot partitions, throttling, and cross-partition queries  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.Cache/redis

<hr />

## WAF-PERF-DB-003
Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL

**Severity:** Required  
**Rationale:** Connection creation takes 20-100ms; pooling reuses connections, reducing latency and preventing connection exhaustion under load  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-PERF-DB-003
Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL

**Severity:** Required  
**Rationale:** Connection creation takes 20-100ms; pooling reuses connections, reducing latency and preventing connection exhaustion under load  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-PERF-DB-003
Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL

**Severity:** Required  
**Rationale:** Connection creation takes 20-100ms; pooling reuses connections, reducing latency and preventing connection exhaustion under load  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-PERF-DB-003
Configure connection pooling for all database connections — exact connection string patterns for SQL, Cosmos, and PostgreSQL

**Severity:** Required  
**Rationale:** Connection creation takes 20-100ms; pooling reuses connections, reducing latency and preventing connection exhaustion under load  
**Agents:** `app-developer, csharp-developer, python-developer, cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Cache/redis

<hr />

## WAF-PERF-DB-004
Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary

**Severity:** Recommended  
**Rationale:** Read replicas handle 50-80% of typical application traffic (reads); offloading reduces primary load and improves read latency  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-PERF-DB-004
Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary

**Severity:** Recommended  
**Rationale:** Read replicas handle 50-80% of typical application traffic (reads); offloading reduces primary load and improves read latency  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-PERF-DB-004
Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary

**Severity:** Recommended  
**Rationale:** Read replicas handle 50-80% of typical application traffic (reads); offloading reduces primary load and improves read latency  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-PERF-DB-004
Configure read replicas for SQL and PostgreSQL to offload read traffic from the primary

**Severity:** Recommended  
**Rationale:** Read replicas handle 50-80% of typical application traffic (reads); offloading reduces primary load and improves read latency  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cache/redis

<hr />

## WAF-PERF-DB-005
Enable Query Performance Insight and diagnostic settings for database performance monitoring

**Severity:** Required  
**Rationale:** Without query monitoring, slow queries go undetected until they cause user-visible performance degradation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-PERF-DB-005
Enable Query Performance Insight and diagnostic settings for database performance monitoring

**Severity:** Required  
**Rationale:** Without query monitoring, slow queries go undetected until they cause user-visible performance degradation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-PERF-DB-005
Enable Query Performance Insight and diagnostic settings for database performance monitoring

**Severity:** Required  
**Rationale:** Without query monitoring, slow queries go undetected until they cause user-visible performance degradation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-PERF-DB-005
Enable Query Performance Insight and diagnostic settings for database performance monitoring

**Severity:** Required  
**Rationale:** Without query monitoring, slow queries go undetected until they cause user-visible performance degradation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Cache/redis

<hr />
