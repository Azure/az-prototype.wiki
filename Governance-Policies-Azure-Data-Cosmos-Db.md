# Cosmos Db
Governance policies for Cosmos Db

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Cosmos DB with Entra RBAC and private endpoint</td><td>Complete Cosmos DB deployment with local auth disabled, RBAC role assignment, private endpoint, and diagnostics</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use account-level keys for application access</td><td>Use Microsoft Entra RBAC with managed identity and Cosmos DB Built-in Data Contributor role</td></tr>
<tr><td>Do not use unlimited containers without TTL policy</td><td>Set TTL on containers with transient data</td></tr>
<tr><td>Do not use Strong consistency unless explicitly justified</td><td>Use Session consistency for most workloads</td></tr>
</tbody>
</table>

### References

- [Cosmos DB security baseline](https://learn.microsoft.com/azure/cosmos-db/security-baseline)
- [Cosmos DB RBAC](https://learn.microsoft.com/azure/cosmos-db/how-to-setup-rbac)
- [Cosmos DB private endpoints](https://learn.microsoft.com/azure/cosmos-db/how-to-configure-private-endpoints)
- [WAF: Cosmos DB service guide](https://learn.microsoft.com/azure/well-architected/service-guides/cosmos-db)
- [Cosmos DB continuous backup](https://learn.microsoft.com/azure/cosmos-db/continuous-backup-restore-introduction)
- [Cosmos DB availability zones](https://learn.microsoft.com/azure/reliability/reliability-cosmos-db-nosql)

<hr />

### Checks (10)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-CDB-001">AZ-CDB-001</a></td><td>Required</td><td>Create Cosmos DB account with Entra RBAC and local auth disabled</td></tr>
<tr><td><a href="#AZ-CDB-002">AZ-CDB-002</a></td><td>Recommended</td><td>Do not use Strong consistency for POC workloads</td></tr>
<tr><td><a href="#AZ-CDB-003">AZ-CDB-003</a></td><td>Recommended</td><td>Use autoscale throughput for variable workloads or serverless for POC</td></tr>
<tr><td><a href="#AZ-CDB-004">AZ-CDB-004</a></td><td>Recommended</td><td>Design partition keys based on query patterns, not just cardinality</td></tr>
<tr><td><a href="#AZ-CDB-005">AZ-CDB-005</a></td><td>Recommended</td><td>Enable continuous backup for point-in-time restore</td></tr>
<tr><td><a href="#AZ-CDB-006">AZ-CDB-006</a></td><td>Recommended</td><td>Configure availability zone support on the Cosmos DB account</td></tr>
<tr><td><a href="#AZ-CDB-007">AZ-CDB-007</a></td><td>Recommended</td><td>Enable Microsoft Defender for Cosmos DB</td></tr>
<tr><td><a href="#AZ-CDB-008">AZ-CDB-008</a></td><td>Recommended</td><td>Configure multi-region replication for critical workloads</td></tr>
<tr><td><a href="#AZ-CDB-009">AZ-CDB-009</a></td><td>Recommended</td><td>Implement TTL (time-to-live) on containers with transient data</td></tr>
<tr><td><a href="#AZ-CDB-010">AZ-CDB-010</a></td><td>Required</td><td>Enable diagnostic settings to Log Analytics workspace</td></tr>
</tbody>
</table>

<hr />

## AZ-CDB-001
Create Cosmos DB account with Entra RBAC and local auth disabled

**Severity:** Required  
**Rationale:** Key-based auth grants full account access and cannot be scoped; Entra RBAC provides fine-grained control  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.DocumentDB/databaseAccounts/sqlRoleAssignments</td><td>Cosmos DB Built-in Data Contributor</td><td>RBAC role assignment granting Cosmos DB Built-in Data Contributor to the application identity</td></tr>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-cosmos</td><td>Private endpoint for Cosmos DB — required when publicNetworkAccess is Disabled</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.documents.azure.com</td><td>Private DNS zone for Cosmos DB private endpoint resolution</td></tr>
</tbody>
</table>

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

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-cosmos</td><td>Diagnostic settings for Cosmos DB to Log Analytics</td></tr>
</tbody>
</table>

<hr />
