# Monitoring

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Logging, diagnostics, and observability gap detection

**2 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-MON-001 | Log retention set to 0 days — configure at least 30 days for compliance and incident investigation.<br /><br />Triggers on: `retention_in_days = 0`, `retention_days = 0` | _all agents_ |
| ANTI-MON-002 | Diagnostic logs or metrics disabled — enable logging for all PaaS resources.<br /><br />Triggers on: `enabled_log_category = []`, `logs_enabled = false`, `metrics_enabled = false` | _all agents_ |

### ANTI-MON-001

Log retention set to 0 days — configure at least 30 days for compliance and incident investigation.

**Triggers on**:

- `retention_in_days = 0`
- `retention_days = 0`

**Correct patterns**:

- `retention_in_days = 30`
- `retentionInDays = 30`

---

### ANTI-MON-002

Diagnostic logs or metrics disabled — enable logging for all PaaS resources.

**Triggers on**:

- `enabled_log_category = []`
- `logs_enabled = false`
- `metrics_enabled = false`

**Correct patterns**:

- `logs_enabled = true`
- `metrics_enabled = true`
- `enabled = true`
- `# Enable diagnostic settings for all PaaS resources`

---
