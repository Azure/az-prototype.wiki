# Cosmos Db
Governance policies for Cosmos Db

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| Cosmos DB with Entra RBAC and private endpoint | Complete Cosmos DB deployment with local auth disabled, RBAC role assignment, private endpoint, and diagnostics |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not use account-level keys for application access | Use Microsoft Entra RBAC with managed identity and Cosmos DB Built-in Data Contributor role |
| Do not use unlimited containers without TTL policy | Set TTL on containers with transient data |
| Do not use Strong consistency unless explicitly justified | Use Session consistency for most workloads |

### References

- [Cosmos DB security baseline](https://learn.microsoft.com/azure/cosmos-db/security-baseline)
- [Cosmos DB RBAC](https://learn.microsoft.com/azure/cosmos-db/how-to-setup-rbac)
- [Cosmos DB private endpoints](https://learn.microsoft.com/azure/cosmos-db/how-to-configure-private-endpoints)
- [WAF: Cosmos DB service guide](https://learn.microsoft.com/azure/well-architected/service-guides/cosmos-db)
- [Cosmos DB continuous backup](https://learn.microsoft.com/azure/cosmos-db/continuous-backup-restore-introduction)
- [Cosmos DB availability zones](https://learn.microsoft.com/azure/reliability/reliability-cosmos-db-nosql)

<hr />

### Checks (10)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-CDB-001](#AZ-CDB-001)</span> | Required | Create Cosmos DB account with Entra RBAC and local auth disabled |
| <span style="text-wrap:nowrap;">[AZ-CDB-002](#AZ-CDB-002)</span> | Recommended | Do not use Strong consistency for POC workloads |
| <span style="text-wrap:nowrap;">[AZ-CDB-003](#AZ-CDB-003)</span> | Recommended | Use autoscale throughput for variable workloads or serverless for POC |
| <span style="text-wrap:nowrap;">[AZ-CDB-004](#AZ-CDB-004)</span> | Recommended | Design partition keys based on query patterns, not just cardinality |
| <span style="text-wrap:nowrap;">[AZ-CDB-005](#AZ-CDB-005)</span> | Recommended | Enable continuous backup for point-in-time restore |
| <span style="text-wrap:nowrap;">[AZ-CDB-006](#AZ-CDB-006)</span> | Recommended | Configure availability zone support on the Cosmos DB account |
| <span style="text-wrap:nowrap;">[AZ-CDB-007](#AZ-CDB-007)</span> | Recommended | Enable Microsoft Defender for Cosmos DB |
| <span style="text-wrap:nowrap;">[AZ-CDB-008](#AZ-CDB-008)</span> | Recommended | Configure multi-region replication for critical workloads |
| <span style="text-wrap:nowrap;">[AZ-CDB-009](#AZ-CDB-009)</span> | Recommended | Implement TTL (time-to-live) on containers with transient data |
| <span style="text-wrap:nowrap;">[AZ-CDB-010](#AZ-CDB-010)</span> | Required | Enable diagnostic settings to Log Analytics workspace |

<hr />

## AZ-CDB-001
Create Cosmos DB account with Entra RBAC and local auth disabled

**Severity:** Required  
**Rationale:** Key-based auth grants full account access and cannot be scoped; Entra RBAC provides fine-grained control  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.DocumentDB/databaseAccounts/sqlRoleAssignments</span> | <span style="text-wrap:nowrap;">Cosmos DB Built-in Data Contributor</span> | RBAC role assignment granting Cosmos DB Built-in Data Contributor to the application identity |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-cosmos</span> | Private endpoint for Cosmos DB — required when publicNetworkAccess is Disabled |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.documents.azure.com</span> | Private DNS zone for Cosmos DB private endpoint resolution |

<hr />

## AZ-CDB-002
Do not use Strong consistency for POC workloads

**Severity:** Recommended  
**Rationale:** Strong consistency has significant latency and cost implications; Session is sufficient for most POCs  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## AZ-CDB-003
Use autoscale throughput for variable workloads or serverless for POC

**Severity:** Recommended  
**Rationale:** Avoids over-provisioning while handling traffic spikes; serverless has no idle cost  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, cost-analyst`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## AZ-CDB-004
Design partition keys based on query patterns, not just cardinality

**Severity:** Recommended  
**Rationale:** Poor partition keys cause hot partitions and throttling  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## AZ-CDB-005
Enable continuous backup for point-in-time restore

**Severity:** Recommended  
**Rationale:** WAF Reliability: Continuous backup provides point-in-time restore capability, recovering from accidental destructive operations and restoring deleted resources  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## AZ-CDB-006
Configure availability zone support on the Cosmos DB account

**Severity:** Recommended  
**Rationale:** WAF Reliability: Availability zones provide segregated power, networking, and cooling, isolating hardware failures to a subset of replicas  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## AZ-CDB-007
Enable Microsoft Defender for Cosmos DB

**Severity:** Recommended  
**Rationale:** WAF Security: Detects attempts to exploit databases, including potential SQL injections, suspicious access patterns, and other exploitation activities  
**Agents:** `cloud-architect, security-reviewer`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## AZ-CDB-008
Configure multi-region replication for critical workloads

**Severity:** Recommended  
**Rationale:** WAF Reliability: Spanning multiple regions ensures workload resilience to regional outages with automatic failover; enable service-managed failover for single-region write accounts  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## AZ-CDB-009
Implement TTL (time-to-live) on containers with transient data

**Severity:** Recommended  
**Rationale:** WAF Cost: TTL automatically deletes unnecessary data, keeping the database clutter-free and optimizing storage costs  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## AZ-CDB-010
Enable diagnostic settings to Log Analytics workspace

**Severity:** Required  
**Rationale:** Audit trail for data access and performance monitoring  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.DocumentDB/databaseAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-cosmos</span> | Diagnostic settings for Cosmos DB to Log Analytics |

<hr />
