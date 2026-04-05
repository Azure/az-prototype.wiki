# Resource Lifecycle
Governance policies for Resource Lifecycle

**Domain:** `cost`

### Patterns

| Name | Description |
| ---- | ----------- |
| Cost-optimized resource lifecycle | Combine auto-shutdown, lifecycle policies, retention limits, mandatory tags, and budget alerts for comprehensive cost governance |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not deploy resources without cost tracking tags | Apply Environment, CostCenter, Owner, and Project tags to every resource |
| Do not set unlimited log retention for dev/POC | Use 30 days for dev/POC; use 90 days with archive tier for production |
| Do not forget to configure budget alerts | Create a monthly budget with 50%, 80%, 100% actual and 120% forecasted thresholds |
| Do not leave dev VMs running 24/7 | Configure auto-shutdown at 7 PM with 30-minute notification |

### References

- [Azure Cost Management best practices](https://learn.microsoft.com/azure/cost-management-billing/costs/cost-mgt-best-practices)
- [Storage lifecycle management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
- [Log Analytics pricing](https://learn.microsoft.com/azure/azure-monitor/logs/cost-logs)
- [Azure budgets](https://learn.microsoft.com/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Azure tagging strategy](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)

<hr />

### Checks (36)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-001](#WAF-COST-LIFE-001)</span> | Required | Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-001](#WAF-COST-LIFE-001)</span> | Required | Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-001](#WAF-COST-LIFE-001)</span> | Required | Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-001](#WAF-COST-LIFE-001)</span> | Required | Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-001](#WAF-COST-LIFE-001)</span> | Required | Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-001](#WAF-COST-LIFE-001)</span> | Required | Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-002](#WAF-COST-LIFE-002)</span> | Required | Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-002](#WAF-COST-LIFE-002)</span> | Required | Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-002](#WAF-COST-LIFE-002)</span> | Required | Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-002](#WAF-COST-LIFE-002)</span> | Required | Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-002](#WAF-COST-LIFE-002)</span> | Required | Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-002](#WAF-COST-LIFE-002)</span> | Required | Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-003](#WAF-COST-LIFE-003)</span> | Required | Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-003](#WAF-COST-LIFE-003)</span> | Required | Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-003](#WAF-COST-LIFE-003)</span> | Required | Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-003](#WAF-COST-LIFE-003)</span> | Required | Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-003](#WAF-COST-LIFE-003)</span> | Required | Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-003](#WAF-COST-LIFE-003)</span> | Required | Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-004](#WAF-COST-LIFE-004)</span> | Required | Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-004](#WAF-COST-LIFE-004)</span> | Required | Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-004](#WAF-COST-LIFE-004)</span> | Required | Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-004](#WAF-COST-LIFE-004)</span> | Required | Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-004](#WAF-COST-LIFE-004)</span> | Required | Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-004](#WAF-COST-LIFE-004)</span> | Required | Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-005](#WAF-COST-LIFE-005)</span> | Required | Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-005](#WAF-COST-LIFE-005)</span> | Required | Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-005](#WAF-COST-LIFE-005)</span> | Required | Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-005](#WAF-COST-LIFE-005)</span> | Required | Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-005](#WAF-COST-LIFE-005)</span> | Required | Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-005](#WAF-COST-LIFE-005)</span> | Required | Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-006](#WAF-COST-LIFE-006)</span> | Required | Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-006](#WAF-COST-LIFE-006)</span> | Required | Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-006](#WAF-COST-LIFE-006)</span> | Required | Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-006](#WAF-COST-LIFE-006)</span> | Required | Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-006](#WAF-COST-LIFE-006)</span> | Required | Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds |
| <span style="text-wrap:nowrap;">[WAF-COST-LIFE-006](#WAF-COST-LIFE-006)</span> | Required | Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds |

<hr />

## WAF-COST-LIFE-001
Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start

**Severity:** Required  
**Rationale:** Dev VMs running 24/7 cost 3x more than VMs with 10-hour daily usage; auto-shutdown eliminates forgotten instances  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-LIFE-001
Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start

**Severity:** Required  
**Rationale:** Dev VMs running 24/7 cost 3x more than VMs with 10-hour daily usage; auto-shutdown eliminates forgotten instances  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.DevTestLab/schedules

<hr />

## WAF-COST-LIFE-001
Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start

**Severity:** Required  
**Rationale:** Dev VMs running 24/7 cost 3x more than VMs with 10-hour daily usage; auto-shutdown eliminates forgotten instances  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />

## WAF-COST-LIFE-001
Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start

**Severity:** Required  
**Rationale:** Dev VMs running 24/7 cost 3x more than VMs with 10-hour daily usage; auto-shutdown eliminates forgotten instances  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-COST-LIFE-001
Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start

**Severity:** Required  
**Rationale:** Dev VMs running 24/7 cost 3x more than VMs with 10-hour daily usage; auto-shutdown eliminates forgotten instances  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.RecoveryServices/vaults

<hr />

## WAF-COST-LIFE-001
Configure auto-shutdown schedules for dev/POC VMs — shut down at 7 PM, no auto-start

**Severity:** Required  
**Rationale:** Dev VMs running 24/7 cost 3x more than VMs with 10-hour daily usage; auto-shutdown eliminates forgotten instances  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Resources/resourceGroups

<hr />

## WAF-COST-LIFE-002
Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days

**Severity:** Required  
**Rationale:** Storage lifecycle policies automatically tier data by age; Cool tier is 50% cheaper than Hot, Archive is 90% cheaper  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-LIFE-002
Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days

**Severity:** Required  
**Rationale:** Storage lifecycle policies automatically tier data by age; Cool tier is 50% cheaper than Hot, Archive is 90% cheaper  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Storage/storageAccounts

<hr />

## WAF-COST-LIFE-002
Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days

**Severity:** Required  
**Rationale:** Storage lifecycle policies automatically tier data by age; Cool tier is 50% cheaper than Hot, Archive is 90% cheaper  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />

## WAF-COST-LIFE-002
Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days

**Severity:** Required  
**Rationale:** Storage lifecycle policies automatically tier data by age; Cool tier is 50% cheaper than Hot, Archive is 90% cheaper  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-COST-LIFE-002
Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days

**Severity:** Required  
**Rationale:** Storage lifecycle policies automatically tier data by age; Cool tier is 50% cheaper than Hot, Archive is 90% cheaper  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.RecoveryServices/vaults

<hr />

## WAF-COST-LIFE-002
Configure storage lifecycle management policies — move to Cool after 30 days, Archive after 90 days, delete after 365 days

**Severity:** Required  
**Rationale:** Storage lifecycle policies automatically tier data by age; Cool tier is 50% cheaper than Hot, Archive is 90% cheaper  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Resources/resourceGroups

<hr />

## WAF-COST-LIFE-003
Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance

**Severity:** Required  
**Rationale:** Log Analytics charges per GB ingested and per day retained beyond 31 days; reducing retention from 90 to 30 days saves ~65%  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, monitoring-agent`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-LIFE-003
Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance

**Severity:** Required  
**Rationale:** Log Analytics charges per GB ingested and per day retained beyond 31 days; reducing retention from 90 to 30 days saves ~65%  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, monitoring-agent`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />

## WAF-COST-LIFE-003
Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance

**Severity:** Required  
**Rationale:** Log Analytics charges per GB ingested and per day retained beyond 31 days; reducing retention from 90 to 30 days saves ~65%  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, monitoring-agent`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />

## WAF-COST-LIFE-003
Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance

**Severity:** Required  
**Rationale:** Log Analytics charges per GB ingested and per day retained beyond 31 days; reducing retention from 90 to 30 days saves ~65%  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, monitoring-agent`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-COST-LIFE-003
Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance

**Severity:** Required  
**Rationale:** Log Analytics charges per GB ingested and per day retained beyond 31 days; reducing retention from 90 to 30 days saves ~65%  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, monitoring-agent`

### Targets

- Microsoft.RecoveryServices/vaults

<hr />

## WAF-COST-LIFE-003
Set appropriate Log Analytics retention — 30 days for dev/POC, 90 days for production, with archive tier for compliance

**Severity:** Required  
**Rationale:** Log Analytics charges per GB ingested and per day retained beyond 31 days; reducing retention from 90 to 30 days saves ~65%  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, monitoring-agent`

### Targets

- Microsoft.Resources/resourceGroups

<hr />

## WAF-COST-LIFE-004
Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production

**Severity:** Required  
**Rationale:** Soft-delete protects against accidental deletion but costs storage; longer retention in dev wastes budget  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-LIFE-004
Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production

**Severity:** Required  
**Rationale:** Soft-delete protects against accidental deletion but costs storage; longer retention in dev wastes budget  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-COST-LIFE-004
Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production

**Severity:** Required  
**Rationale:** Soft-delete protects against accidental deletion but costs storage; longer retention in dev wastes budget  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />

## WAF-COST-LIFE-004
Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production

**Severity:** Required  
**Rationale:** Soft-delete protects against accidental deletion but costs storage; longer retention in dev wastes budget  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-COST-LIFE-004
Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production

**Severity:** Required  
**Rationale:** Soft-delete protects against accidental deletion but costs storage; longer retention in dev wastes budget  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.RecoveryServices/vaults

<hr />

## WAF-COST-LIFE-004
Configure appropriate soft-delete retention periods — shorter for dev/POC, longer for production

**Severity:** Required  
**Rationale:** Soft-delete protects against accidental deletion but costs storage; longer retention in dev wastes budget  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Resources/resourceGroups

<hr />

## WAF-COST-LIFE-005
Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project

**Severity:** Required  
**Rationale:** Tags enable cost allocation, showback/chargeback, and automated cleanup of orphaned resources  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, project-manager`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-COST-LIFE-005
Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project

**Severity:** Required  
**Rationale:** Tags enable cost allocation, showback/chargeback, and automated cleanup of orphaned resources  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, project-manager`

### Targets

- Microsoft.Resources/resourceGroups
- Microsoft.Web/serverfarms

<hr />

## WAF-COST-LIFE-005
Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project

**Severity:** Required  
**Rationale:** Tags enable cost allocation, showback/chargeback, and automated cleanup of orphaned resources  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, project-manager`

### Targets

- Microsoft.OperationalInsights/workspaces

<hr />

## WAF-COST-LIFE-005
Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project

**Severity:** Required  
**Rationale:** Tags enable cost allocation, showback/chargeback, and automated cleanup of orphaned resources  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, project-manager`

### Targets

- Microsoft.KeyVault/vaults

<hr />

## WAF-COST-LIFE-005
Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project

**Severity:** Required  
**Rationale:** Tags enable cost allocation, showback/chargeback, and automated cleanup of orphaned resources  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, project-manager`

### Targets

- Microsoft.RecoveryServices/vaults

<hr />

## WAF-COST-LIFE-005
Apply mandatory cost tracking tags to all resources — Environment, CostCenter, Owner, Project

**Severity:** Required  
**Rationale:** Tags enable cost allocation, showback/chargeback, and automated cleanup of orphaned resources  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst, project-manager`

### Targets

- Microsoft.Resources/resourceGroups

<hr />

## WAF-COST-LIFE-006
Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds

**Severity:** Required  
**Rationale:** Budget alerts provide early warning before costs exceed expectations; without them, overspend is only discovered on invoices  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Compute/virtualMachines

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for budget alert notifications — required for budget alerts to trigger email/webhook notifications |

<hr />

## WAF-COST-LIFE-006
Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds

**Severity:** Required  
**Rationale:** Budget alerts provide early warning before costs exceed expectations; without them, overspend is only discovered on invoices  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Consumption/budgets
- Microsoft.Insights/actionGroups

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for budget alert notifications — required for budget alerts to trigger email/webhook notifications |

<hr />

## WAF-COST-LIFE-006
Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds

**Severity:** Required  
**Rationale:** Budget alerts provide early warning before costs exceed expectations; without them, overspend is only discovered on invoices  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.OperationalInsights/workspaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for budget alert notifications — required for budget alerts to trigger email/webhook notifications |

<hr />

## WAF-COST-LIFE-006
Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds

**Severity:** Required  
**Rationale:** Budget alerts provide early warning before costs exceed expectations; without them, overspend is only discovered on invoices  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.KeyVault/vaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for budget alert notifications — required for budget alerts to trigger email/webhook notifications |

<hr />

## WAF-COST-LIFE-006
Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds

**Severity:** Required  
**Rationale:** Budget alerts provide early warning before costs exceed expectations; without them, overspend is only discovered on invoices  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.RecoveryServices/vaults

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for budget alert notifications — required for budget alerts to trigger email/webhook notifications |

<hr />

## WAF-COST-LIFE-006
Configure Azure budget alerts with action groups — monthly budget with 50%, 80%, 100%, and 120% thresholds

**Severity:** Required  
**Rationale:** Budget alerts provide early warning before costs exceed expectations; without them, overspend is only discovered on invoices  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, cost-analyst`

### Targets

- Microsoft.Resources/resourceGroups

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/actionGroups</span> | <span style="text-wrap:nowrap;">ag-ops</span> | Action group for budget alert notifications — required for budget alerts to trigger email/webhook notifications |

<hr />
