# Resource Lifecycle
Governance policies for Resource Lifecycle

**Domain:** `cost`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Cost-optimized resource lifecycle</td><td>Combine auto-shutdown, lifecycle policies, retention limits, mandatory tags, and budget alerts for comprehensive cost governance</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy resources without cost tracking tags</td><td>Apply Environment, CostCenter, Owner, and Project tags to every resource</td></tr>
<tr><td>Do not set unlimited log retention for dev/POC</td><td>Use 30 days for dev/POC; use 90 days with archive tier for production</td></tr>
<tr><td>Do not forget to configure budget alerts</td><td>Create a monthly budget with 50%, 80%, 100% actual and 120% forecasted thresholds</td></tr>
<tr><td>Do not leave dev VMs running 24/7</td><td>Configure auto-shutdown at 7 PM with 30-minute notification</td></tr>
</tbody>
</table>

### References

- [Azure Cost Management best practices](https://learn.microsoft.com/azure/cost-management-billing/costs/cost-mgt-best-practices)
- [Storage lifecycle management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
- [Log Analytics pricing](https://learn.microsoft.com/azure/azure-monitor/logs/cost-logs)
- [Azure budgets](https://learn.microsoft.com/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Azure tagging strategy](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)

<hr />

### Checks (6)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-COST-LIFE-001">WAF-COST-LIFE-001</a></td><td>Required</td><td>Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start</td></tr>
<tr><td><a href="#WAF-COST-LIFE-002">WAF-COST-LIFE-002</a></td><td>Required</td><td>Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days</td></tr>
<tr><td><a href="#WAF-COST-LIFE-003">WAF-COST-LIFE-003</a></td><td>Required</td><td>Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance</td></tr>
<tr><td><a href="#WAF-COST-LIFE-004">WAF-COST-LIFE-004</a></td><td>Required</td><td>Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production</td></tr>
<tr><td><a href="#WAF-COST-LIFE-005">WAF-COST-LIFE-005</a></td><td>Required</td><td>Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project</td></tr>
<tr><td><a href="#WAF-COST-LIFE-006">WAF-COST-LIFE-006</a></td><td>Required</td><td>Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds</td></tr>
</tbody>
</table>

<hr />

## WAF-COST-LIFE-001
Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start

**Severity:** Required  
**Rationale:** Dev VMs running 24/7 cost 3x more than VMs with 10-hour daily usage; auto-shutdown eliminates forgotten instances  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines
- Microsoft.DevTestLab/schedules
- Microsoft.OperationalInsights/workspaces
- Microsoft.KeyVault/vaults
- Microsoft.RecoveryServices/vaults
- Microsoft.Resources/resourceGroups

<hr />

## WAF-COST-LIFE-002
Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days

**Severity:** Required  
**Rationale:** Storage lifecycle policies automatically tier data by age; Cool tier is 50% cheaper than Hot, Archive is 90% cheaper  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines
- Microsoft.Storage/storageAccounts
- Microsoft.OperationalInsights/workspaces
- Microsoft.KeyVault/vaults
- Microsoft.RecoveryServices/vaults
- Microsoft.Resources/resourceGroups

<hr />

## WAF-COST-LIFE-003
Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance

**Severity:** Required  
**Rationale:** Log Analytics charges per GB ingested and per day retained beyond 31 days; reducing retention from 90 to 30 days saves ~65%  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, monitoring-agent`

### Targets

- Microsoft.Compute/virtualMachines
- Microsoft.OperationalInsights/workspaces
- Microsoft.KeyVault/vaults
- Microsoft.RecoveryServices/vaults
- Microsoft.Resources/resourceGroups

<hr />

## WAF-COST-LIFE-004
Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production

**Severity:** Required  
**Rationale:** Soft-delete protects against accidental deletion but costs storage; longer retention in dev wastes budget  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines
- Microsoft.KeyVault/vaults
- Microsoft.OperationalInsights/workspaces
- Microsoft.RecoveryServices/vaults
- Microsoft.Resources/resourceGroups

<hr />

## WAF-COST-LIFE-005
Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project

**Severity:** Required  
**Rationale:** Tags enable cost allocation, showback/chargeback, and automated cleanup of orphaned resources  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, project-manager`

### Targets

- Microsoft.Compute/virtualMachines
- Microsoft.Resources/resourceGroups
- Microsoft.Web/serverfarms
- Microsoft.OperationalInsights/workspaces
- Microsoft.KeyVault/vaults
- Microsoft.RecoveryServices/vaults
- Microsoft.Resources/resourceGroups

<hr />

## WAF-COST-LIFE-006
Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds

**Severity:** Required  
**Rationale:** Budget alerts provide early warning before costs exceed expectations; without them, overspend is only discovered on invoices  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines
- Microsoft.Consumption/budgets
- Microsoft.Insights/actionGroups
- Microsoft.OperationalInsights/workspaces
- Microsoft.KeyVault/vaults
- Microsoft.RecoveryServices/vaults
- Microsoft.Resources/resourceGroups

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Insights/actionGroups</td><td>ag-ops</td><td>Action group for budget alert notifications — required for budget alerts to trigger email/webhook notifications</td></tr>
</tbody>
</table>

<hr />
