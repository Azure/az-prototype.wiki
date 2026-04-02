# Networking

Anti-patterns are automatically detected in AI-generated output after each stage. When a pattern matches and no safe pattern exempts it, a warning is shown.

Network isolation, firewall rules, and public exposure detection

**8 checks**

---

| Check | Description | Agents |
| ----- | ----------- | ------ |
| ANTI-NET-001 | Public network access is enabled — disable public access and use private endpoints or service endpoints. This applies to ALL environments including POC.<br /><br />Triggers on: `public_network_access_enabled = true`, `public_network_access = "enabled"`, `publicnetworkaccess = "enabled"`, `publicnetworkaccessforingestion = "enabled"`, `publicnetworkaccessforquery = "enabled"`<br />Exempted by: `public_network_access_enabled = false`, `publicnetworkaccess = "disabled"`, `publicnetworkaccessforingestion = "disabled"`, `publicnetworkaccessforquery = "disabled"`, `public_network_access_enabled = var.` | _all agents_ |
| ANTI-NET-002 | Overly permissive network rule detected (0.0.0.0/0) — use specific IP ranges or service tags.<br /><br />Triggers on: `0.0.0.0/0`, `0.0.0.0-255.255.255.255`<br />Exempted by: `do not allow 0.0.0.0`, `avoid 0.0.0.0` | _all agents_ |
| ANTI-NET-003 | Direct external ingress detected — consider using API Management or Front Door as a gateway.<br /><br />Triggers on: `ingress_type = "external"`, `external_enabled = true`<br />Exempted by: `apim`, `api management`, `front door`, `application gateway` | _all agents_ |
| ANTI-NET-004 | VNET integration disabled — enable VNET integration for backend connectivity to private resources.<br /><br />Triggers on: `vnet_route_all_enabled = false`, `virtual_network_subnet_id = null` | _all agents_ |
| ANTI-NET-005 | Empty IP restrictions — configure IP restrictions or use VNET integration to limit access.<br /><br />Triggers on: `ip_restriction = []`, `scm_ip_restriction = []`<br />Exempted by: `ip_restriction = var.` | _all agents_ |
| ANTI-NET-006 | Private endpoint references a VNet as its privateLinkServiceId — VNets are not valid Private Link targets. ARM will reject this with HTTP 400. Do NOT create placeholder private endpoints in the networking stage. Private endpoints belong in their respective service stages.<br /><br />Triggers on: `privateLinkServiceId = azapi_resource.vnet`, `privateLinkServiceId = azapi_resource.virtual_network`, `private_link_service_id = azurerm_virtual_network` | _all agents_ |
| ANTI-NET-007 | VNet or NSG diagnostic settings detected. These resources only support AllMetrics for diagnostics, not log categories. Using categoryGroup = "allLogs" on VNet/NSG causes ARM HTTP 400. Use category = "AllMetrics" only.<br /><br />Triggers on: `diag_vnet`, `diag_nsg`, `diagnostics_vnet`, `diagnostics_nsg`<br />Exempted by: `category = "AllMetrics"` | _all agents_ |
| ANTI-NET-008 | Diagnostic settings created for NSG resource. NSGs do NOT support any diagnostic setting categories (no logs, no metrics). ARM will reject with HTTP 400. Remove the diagnostic settings resource for NSGs entirely.<br /><br />Triggers on: `nsg_pe_diag`, `nsg_aca_diag`, `nsg_diag`, `diagnosticsettings" {
`<br />Exempted by: `# NSGs do not support diagnostic settings` | _all agents_ |

### ANTI-NET-001

Public network access is enabled — disable public access and use private endpoints or service endpoints. This applies to ALL environments including POC.

**Triggers on**:

- `public_network_access_enabled = true`
- `public_network_access = "enabled"`
- `publicnetworkaccess = "enabled"`
- `publicnetworkaccessforingestion = "enabled"`
- `publicnetworkaccessforquery = "enabled"`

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

- `ip_restriction = var.`

---

### ANTI-NET-006

Private endpoint references a VNet as its privateLinkServiceId — VNets are not valid Private Link targets. ARM will reject this with HTTP 400. Do NOT create placeholder private endpoints in the networking stage. Private endpoints belong in their respective service stages.

**Triggers on**:

- `privateLinkServiceId = azapi_resource.vnet`
- `privateLinkServiceId = azapi_resource.virtual_network`
- `private_link_service_id = azurerm_virtual_network`

**Correct patterns**:

- `# Do NOT create placeholder private endpoints`
- `# Private endpoints belong in service stages, not the networking stage`

---

### ANTI-NET-007

VNet or NSG diagnostic settings detected. These resources only support AllMetrics for diagnostics, not log categories. Using categoryGroup = "allLogs" on VNet/NSG causes ARM HTTP 400. Use category = "AllMetrics" only.

**Triggers on**:

- `diag_vnet`
- `diag_nsg`
- `diagnostics_vnet`
- `diagnostics_nsg`

**Exempted by**:

- `category = "AllMetrics"`

**Correct patterns**:

- `category = "AllMetrics"`
- `# VNets and NSGs only support AllMetrics, not log categories`

---

### ANTI-NET-008

Diagnostic settings created for NSG resource. NSGs do NOT support any diagnostic setting categories (no logs, no metrics). ARM will reject with HTTP 400. Remove the diagnostic settings resource for NSGs entirely.

**Triggers on**:

- `nsg_pe_diag`
- `nsg_aca_diag`
- `nsg_diag`
- `diagnosticsettings" {
`

**Exempted by**:

- `# NSGs do not support diagnostic settings`

**Correct patterns**:

- `# NSGs do NOT support diagnostic settings — no log or metric categories`

---
