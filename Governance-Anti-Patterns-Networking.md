# Networking

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Network isolation, firewall rules, and public exposure detection

**5 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-NET-001 | Public network access is enabled — disable public access and use private endpoints or service endpoints. This applies to ALL environments including POC.<br /><br />Triggers on: `public_network_access_enabled = true`, `public_network_access = "enabled"`, `publicnetworkaccess = "enabled"`, `publicnetworkaccessforingestion = "enabled"`, `publicnetworkaccessforquery = "enabled"`<br />Exempted by: `public_network_access_enabled = false`, `publicnetworkaccess = "disabled"`, `publicnetworkaccessforingestion = "disabled"`, `publicnetworkaccessforquery = "disabled"`, `public_network_access_enabled = var.` | _all agents_ |
| ANTI-NET-002 | Overly permissive network rule detected (0.0.0.0/0) — use specific IP ranges or service tags.<br /><br />Triggers on: `0.0.0.0/0`, `0.0.0.0-255.255.255.255`<br />Exempted by: `do not allow 0.0.0.0`, `avoid 0.0.0.0` | _all agents_ |
| ANTI-NET-003 | Direct external ingress detected — consider using API Management or Front Door as a gateway.<br /><br />Triggers on: `ingress_type = "external"`, `external_enabled = true`<br />Exempted by: `apim`, `api management`, `front door`, `application gateway` | _all agents_ |
| ANTI-NET-004 | VNET integration disabled — enable VNET integration for backend connectivity to private resources.<br /><br />Triggers on: `vnet_route_all_enabled = false`, `virtual_network_subnet_id = null` | _all agents_ |
| ANTI-NET-005 | Empty IP restrictions — configure IP restrictions or use VNET integration to limit access.<br /><br />Triggers on: `ip_restriction = []`, `scm_ip_restriction = []`<br />Exempted by: `allow all`, `development` | _all agents_ |

### ANTI-NET-001

Public network access is enabled — disable public access and use private endpoints or service endpoints. This applies to ALL environments including POC.

**Triggers on**:

- `public_network_access_enabled = true`
- `public_network_access = "enabled"`
- `publicnetworkaccess = "enabled"`
- `publicnetworkaccessforingestion = "enabled"`
- `publicnetworkaccessforquery = "enabled"`
- `# poc acceptable`
- `# production backlog`

**Exempted by**:

- `public_network_access_enabled = false`
- `publicnetworkaccess = "disabled"`
- `publicnetworkaccessforingestion = "disabled"`
- `publicnetworkaccessforquery = "disabled"`
- `public_network_access_enabled = var.`

**Correct patterns**:

- `publicNetworkAccess = "Disabled"`
- `public_network_access_enabled = false`
- `publicNetworkAccessForIngestion = "Disabled"`
- `publicNetworkAccessForQuery = "Disabled"`

---

### ANTI-NET-002

Overly permissive network rule detected (0.0.0.0/0) — use specific IP ranges or service tags.

**Triggers on**:

- `0.0.0.0/0`
- `0.0.0.0-255.255.255.255`

**Exempted by**:

- `do not allow 0.0.0.0`
- `avoid 0.0.0.0`

---

### ANTI-NET-003

Direct external ingress detected — consider using API Management or Front Door as a gateway.

**Triggers on**:

- `ingress_type = "external"`
- `external_enabled = true`

**Exempted by**:

- `apim`
- `api management`
- `front door`
- `application gateway`

---

### ANTI-NET-004

VNET integration disabled — enable VNET integration for backend connectivity to private resources.

**Triggers on**:

- `vnet_route_all_enabled = false`
- `virtual_network_subnet_id = null`

---

### ANTI-NET-005

Empty IP restrictions — configure IP restrictions or use VNET integration to limit access.

**Triggers on**:

- `ip_restriction = []`
- `scm_ip_restriction = []`

**Exempted by**:

- `allow all`
- `development`

---
