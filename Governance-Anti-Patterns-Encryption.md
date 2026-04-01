# Encryption

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

TLS enforcement, encryption at rest, and transport security detection

**3 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-ENC-001 | Outdated TLS version detected — enforce minimum TLS 1.2 for all connections.<br /><br />Triggers on: `min_tls_version = "1.0"`, `min_tls_version = "1.1"`, `minimum_tls_version = "1.0"`, `minimum_tls_version = "1.1"`, `tls1_0` | _all agents_ |
| ANTI-ENC-002 | HTTPS enforcement disabled — set https_only = true to redirect all HTTP to HTTPS.<br /><br />Triggers on: `https_only = false`, `https_required = false` | _all agents_ |
| ANTI-ENC-003 | SSL enforcement disabled — enable SSL enforcement with TLS 1.2 minimum.<br /><br />Triggers on: `ssl_enforcement_enabled = false`, `ssl_minimal_tls_version_enforced = "tldisabled"` | _all agents_ |

### ANTI-ENC-001

Outdated TLS version detected — enforce minimum TLS 1.2 for all connections.

**Triggers on**:

- `min_tls_version = "1.0"`
- `min_tls_version = "1.1"`
- `minimum_tls_version = "1.0"`
- `minimum_tls_version = "1.1"`
- `tls1_0`
- `tls1_1`

**Correct patterns**:

- `min_tls_version = "1.2"`
- `minimum_tls_version = "1.2"`
- `minimalTlsVersion = "1.2"`
- `minimumTlsVersion = "TLS1_2"`

---

### ANTI-ENC-002

HTTPS enforcement disabled — set https_only = true to redirect all HTTP to HTTPS.

**Triggers on**:

- `https_only = false`
- `https_required = false`

**Correct patterns**:

- `https_only = true`
- `httpsOnly = true`

---

### ANTI-ENC-003

SSL enforcement disabled — enable SSL enforcement with TLS 1.2 minimum.

**Triggers on**:

- `ssl_enforcement_enabled = false`
- `ssl_minimal_tls_version_enforced = "tldisabled"`

**Correct patterns**:

- `ssl_enforcement_enabled = true`
- `sslEnforcement = "Enabled"`
- `ssl_minimal_tls_version_enforced = "TLS1_2"`
- `minimalTlsVersion = "TLS1_2"`

---
