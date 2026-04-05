# Cost
Oversized SKUs, missing autoscale, and cost-inefficient configurations for POC

**Domain:** `cost`

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#ANTI-COST-001">ANTI-COST-001</a></td><td>Premium/Enterprise SKU detected — use Basic or Standard tier for POC unless explicitly required.</td></tr>
<tr><td><a href="#ANTI-COST-002">ANTI-COST-002</a></td><td>min_replicas > 0 detected — use min_replicas = 0 for scale-to-zero in POC.</td></tr>
<tr><td><a href="#ANTI-COST-003">ANTI-COST-003</a></td><td>Reserved capacity/instance detected — use pay-as-you-go pricing for POC workloads.</td></tr>
</tbody>
</table>

<hr />

## ANTI-COST-001
Premium/Enterprise SKU detected — use Basic or Standard tier for POC unless explicitly required.

**Rationale:** Premium and Enterprise SKUs are 10-50x more expensive than Basic/Standard tiers and rarely needed for POC validation.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Web/sites</li><li>Microsoft.Web/serverfarms</li><li>Microsoft.Cache/redis</li><li>Microsoft.ServiceBus/namespaces</li></ul></td><td><ul><li>'sku_name = "p1v3"'</li><li>'sku_name = "p2v3"'</li><li>'sku_name = "p3v3"'</li><li>'sku_name = "premium"'</li></ul></td><td><ul><li>'sku_name = "B1"'</li><li>'sku_name = "S1"'</li><li>'sku_name = "Y1"'</li><li>'name = "Basic"'</li><li>'name = "Standard"'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COST-002
min_replicas > 0 detected — use min_replicas = 0 for scale-to-zero in POC.

**Rationale:** Minimum replica count of 1+ means the app runs continuously even with no traffic, consuming resources unnecessarily.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.App/containerApps</li></ul></td><td><ul><li>'min_replicas = 1'</li><li>'minimum_instance_count = 1'</li></ul></td><td><ul><li>'min_replicas = 0'</li><li>'minReplicas = 0'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-COST-003
Reserved capacity/instance detected — use pay-as-you-go pricing for POC workloads.

**Rationale:** Reserved capacity requires 1-3 year commitments — POC workloads should use pay-as-you-go pricing.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td>*All*</td><td><ul><li>'reserved_capacity'</li><li>'reserved_instance'</li></ul></td><td><ul><li>'# Use pay-as-you-go pricing for POC workloads'</li></ul></td></tr>
</tbody>
</table>

<hr />
