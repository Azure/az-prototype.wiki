# Monitoring

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Logging, diagnostics, and observability gap detection

**3 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-MON-001 | Log retention set to 0 days — configure at least 30 days for compliance and incident investigation.<br /><br />Triggers on: `retention_in_days = 0`, `retention_days = 0` | _all agents_ |
| ANTI-MON-002 | Diagnostic logs or metrics disabled — enable logging for all PaaS resources.<br /><br />Triggers on: `enabled_log_category = []`, `logs_enabled = false`, `metrics_enabled = false` | _all agents_ |
| ANTI-MON-003 | InstrumentationKey output detected — InstrumentationKey is deprecated and does not support regional ingestion. Use connection_string instead.<br /><br />Triggers on: `instrumentation_key`, `instrumentationkey`<br />Exempted by: `# deprecated`, `use connection_string`, `do not use instrumentationkey` | _all agents_ |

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

### ANTI-MON-003

InstrumentationKey output detected — InstrumentationKey is deprecated and does not support regional ingestion. Use connection_string instead.

**Triggers on**:

- `instrumentation_key`
- `instrumentationkey`

**Exempted by**:

- `# deprecated`
- `use connection_string`
- `do not use instrumentationkey`

**Correct patterns**:

- `connection_string`
- `# Use connection_string instead of InstrumentationKey`

---
