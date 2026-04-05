# Sku Selection
Governance policies for Sku Selection

**Domain:** `cost`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Environment-tiered SKU selection</td><td>Select SKUs based on environment: dev/POC uses lowest viable tier, production uses appropriate performance tier with redundancy</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not use the same SKU for dev and production environments</td><td>Use tiered SKU selection — burstable/basic/consumption for dev, standard/premium for production</td></tr>
<tr><td>Do not select SKUs based solely on feature availability</td><td>Balance features against cost — many premium features are unnecessary for POC validation</td></tr>
<tr><td>Do not use Classic or deprecated resource types</td><td>Use current-generation resource types (StorageV2, Gen5 SQL, Flexible PostgreSQL)</td></tr>
</tbody>
</table>

### References

- [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/)
- [App Service pricing](https://azure.microsoft.com/pricing/details/app-service/)
- [Azure SQL Database pricing](https://azure.microsoft.com/pricing/details/azure-sql-database/)
- [Cosmos DB pricing](https://azure.microsoft.com/pricing/details/cosmos-db/)
- [Azure Cache for Redis pricing](https://azure.microsoft.com/pricing/details/cache/)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-COST-SKU-001">WAF-COST-SKU-001</a></td><td>Required</td><td>Select appropriate compute SKU based on environment tier — B-series for dev/POC, D-series for production</td></tr>
<tr><td><a href="#WAF-COST-SKU-002">WAF-COST-SKU-002</a></td><td>Required</td><td>Select appropriate database SKU based on environment tier — serverless/burstable for dev, provisioned/GP for production</td></tr>
<tr><td><a href="#WAF-COST-SKU-003">WAF-COST-SKU-003</a></td><td>Required</td><td>Select appropriate storage redundancy — LRS for dev/POC, GRS or ZRS for production; use tiered access (Hot/Cool/Archive)</td></tr>
<tr><td><a href="#WAF-COST-SKU-004">WAF-COST-SKU-004</a></td><td>Required</td><td>Select appropriate networking SKU — Basic for dev/POC, Standard for production</td></tr>
<tr><td><a href="#WAF-COST-SKU-005">WAF-COST-SKU-005</a></td><td>Required</td><td>Select appropriate cache SKU — Basic C0 for dev/POC, Standard C1+ for staging, Premium for production clustering</td></tr>
</tbody>
</table>

<hr />

## WAF-COST-SKU-001
Select appropriate compute SKU based on environment tier — B-series for dev/POC, D-series for production

**Severity:** Required  
**Rationale:** Compute is typically the largest cost driver; right-sizing by environment prevents overspending on dev while ensuring production performance  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Compute/virtualMachines
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Web/serverfarms
- Microsoft.App/managedEnvironments
- Microsoft.Compute/virtualMachines
- Microsoft.Network/loadBalancers
- Microsoft.Network/frontDoors
- Microsoft.Network/virtualNetworkGateways
- Microsoft.Cache/redis

<hr />

## WAF-COST-SKU-002
Select appropriate database SKU based on environment tier — serverless/burstable for dev, provisioned/GP for production

**Severity:** Required  
**Rationale:** Database costs can exceed compute; serverless and burstable tiers eliminate idle costs in dev  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Compute/virtualMachines
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Network/loadBalancers
- Microsoft.Network/frontDoors
- Microsoft.Network/virtualNetworkGateways
- Microsoft.Cache/redis

<hr />

## WAF-COST-SKU-003
Select appropriate storage redundancy — LRS for dev/POC, GRS or ZRS for production; use tiered access (Hot/Cool/Archive)

**Severity:** Required  
**Rationale:** Storage redundancy costs scale linearly; LRS is 2-3x cheaper than GRS. Access tiers reduce costs for infrequently accessed data  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Compute/virtualMachines
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Storage/storageAccounts
- Microsoft.Network/loadBalancers
- Microsoft.Network/frontDoors
- Microsoft.Network/virtualNetworkGateways
- Microsoft.Cache/redis

<hr />

## WAF-COST-SKU-004
Select appropriate networking SKU — Basic for dev/POC, Standard for production

**Severity:** Required  
**Rationale:** Networking services vary significantly in cost by tier; Basic SKUs are sufficient for development  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Compute/virtualMachines
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Network/loadBalancers
- Microsoft.Cdn/profiles
- Microsoft.Network/virtualNetworkGateways
- Microsoft.Network/loadBalancers
- Microsoft.Network/frontDoors
- Microsoft.Network/virtualNetworkGateways
- Microsoft.Cache/redis

<hr />

## WAF-COST-SKU-005
Select appropriate cache SKU — Basic C0 for dev/POC, Standard C1+ for staging, Premium for production clustering

**Severity:** Required  
**Rationale:** Redis cache pricing varies 10x between tiers; Basic is sufficient for development caching scenarios  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites
- Microsoft.App/containerApps
- Microsoft.Compute/virtualMachines
- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers
- Microsoft.Cache/redis
- Microsoft.Network/loadBalancers
- Microsoft.Network/frontDoors
- Microsoft.Network/virtualNetworkGateways

<hr />
