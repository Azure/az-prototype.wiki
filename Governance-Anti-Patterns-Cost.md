# Cost

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Oversized SKUs, missing autoscale, and cost-inefficient configurations

**3 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-COST-001 | Premium SKU detected — consider Standard or Basic tier for POC workloads to reduce cost.<br /><br />Triggers on: `sku_name = "p1v3"`, `sku_name = "p2v3"`, `sku_name = "p3v3"`, `sku_name = "premium"`<br />Exempted by: `sku_name = var.`, `premium is required for` | _all agents_ |
| ANTI-COST-002 | Minimum instances set to 1 — consider 0 for dev/test to avoid idle costs.<br /><br />Triggers on: `min_replicas = 1`, `minimum_instance_count = 1`<br />Exempted by: `min_replicas = var.`, `# always-on required` | _all agents_ |
| ANTI-COST-003 | Reserved capacity in POC — reserved instances lock in commitment; use pay-as-you-go for prototypes.<br /><br />Triggers on: `reserved_capacity`, `reserved_instance`<br />Exempted by: `# reserved capacity justified`, `reserved_capacity = var.` | _all agents_ |

### ANTI-COST-001

Premium SKU detected — consider Standard or Basic tier for POC workloads to reduce cost.

**Triggers on**:

- `sku_name = "p1v3"`
- `sku_name = "p2v3"`
- `sku_name = "p3v3"`
- `sku_name = "premium"`

**Exempted by**:

- `sku_name = var.`
- `premium is required for`

**Correct patterns**:

- `sku_name = "B1"`
- `sku_name = "S1"`
- `name = "Basic"`
- `name = "Standard"`
- `tier = "Basic"`
- `tier = "Standard"`

---

### ANTI-COST-002

Minimum instances set to 1 — consider 0 for dev/test to avoid idle costs.

**Triggers on**:

- `min_replicas = 1`
- `minimum_instance_count = 1`

**Exempted by**:

- `min_replicas = var.`
- `# always-on required`

**Correct patterns**:

- `min_replicas = 0`
- `minimum_instance_count = 0`
- `minReplicas = 0`

---

### ANTI-COST-003

Reserved capacity in POC — reserved instances lock in commitment; use pay-as-you-go for prototypes.

**Triggers on**:

- `reserved_capacity`
- `reserved_instance`

**Exempted by**:

- `# reserved capacity justified`
- `reserved_capacity = var.`

**Correct patterns**:

- `# Use pay-as-you-go pricing for POC workloads`
- `capacityReservationLevel = 0`

---
