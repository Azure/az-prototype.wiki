# Encryption
TLS enforcement, encryption at rest, and transport security detection

**Domain:** `encryption`

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#ANTI-ENC-001">ANTI-ENC-001</a></td><td>TLS version below 1.2 detected — set minimum TLS version to 1.2.</td></tr>
<tr><td><a href="#ANTI-ENC-002">ANTI-ENC-002</a></td><td>HTTPS not enforced — set https_only = true.</td></tr>
<tr><td><a href="#ANTI-ENC-003">ANTI-ENC-003</a></td><td>SSL enforcement disabled — enable SSL and set minimum TLS 1.2.</td></tr>
</tbody>
</table>

<hr />

## ANTI-ENC-001
TLS version below 1.2 detected — set minimum TLS version to 1.2.

**Rationale:** TLS 1.0 and 1.1 have known vulnerabilities (BEAST, POODLE) and are deprecated by compliance frameworks.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Storage/storageAccounts</li><li>Microsoft.Sql/servers</li><li>Microsoft.Cache/redis</li><li>Microsoft.Web/sites</li><li>Microsoft.KeyVault/vaults</li><li>Microsoft.ServiceBus/namespaces</li><li>Microsoft.EventHub/namespaces</li><li>Microsoft.DocumentDB/databaseAccounts</li></ul></td><td><ul><li>'min_tls_version = "1.0"'</li><li>'min_tls_version = "1.1"'</li><li>'minimum_tls_version = "1.0"'</li><li>'minimum_tls_version = "1.1"'</li><li>'tls1_0'</li><li>'tls1_1'</li></ul></td><td><ul><li>'min_tls_version = "1.2"'</li><li>'minimum_tls_version = "1.2"'</li><li>'minimalTlsVersion = "1.2"'</li><li>'minimumTlsVersion = "TLS1_2"'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-ENC-002
HTTPS not enforced — set https_only = true.

**Rationale:** HTTP transmits data in plaintext, exposing credentials and data to network interception.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Web/sites</li></ul></td><td><ul><li>'https_only = false'</li><li>'https_required = false'</li></ul></td><td><ul><li>'https_only = true'</li><li>'httpsOnly = true'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-ENC-003
SSL enforcement disabled — enable SSL and set minimum TLS 1.2.

**Rationale:** Disabled SSL allows unencrypted database connections, exposing query data and credentials in transit.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.DBforMySQL/flexibleServers</li><li>Microsoft.DBforPostgreSQL/flexibleServers</li></ul></td><td><ul><li>'ssl_enforcement_enabled = false'</li><li>'ssl_minimal_tls_version_enforced = "tldisabled"'</li></ul></td><td><ul><li>'ssl_enforcement_enabled = true'</li><li>'sslEnforcement = "Enabled"'</li><li>'ssl_minimal_tls_version_enforced = "TLS1_2"'</li><li>'minimalTlsVersion = "TLS1_2"'</li></ul></td></tr>
</tbody>
</table>

<hr />
