# Monitoring
Logging, diagnostics, and observability gap detection

**Domain:** `monitoring`

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#ANTI-MON-001">ANTI-MON-001</a></td><td>Log retention set to 0 days — set retention_in_days to at least 30 for POC.</td></tr>
<tr><td><a href="#ANTI-MON-002">ANTI-MON-002</a></td><td>Logging or metrics disabled in diagnostic settings — enable both for observability.</td></tr>
<tr><td><a href="#ANTI-MON-003">ANTI-MON-003</a></td><td>InstrumentationKey detected — use ConnectionString (APPLICATIONINSIGHTS_CONNECTION_STRING) instead.</td></tr>
</tbody>
</table>

<hr />

## ANTI-MON-001
Log retention set to 0 days — set retention_in_days to at least 30 for POC.

**Rationale:** Zero retention means logs are immediately discarded, making incident investigation impossible.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Insights/diagnosticSettings</li><li>Microsoft.OperationalInsights/workspaces</li></ul></td><td><ul><li>'retention_in_days = 0'</li><li>'retention_days = 0'</li></ul></td><td><ul><li>'retention_in_days = 30'</li><li>'retentionInDays = 30'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-MON-002
Logging or metrics disabled in diagnostic settings — enable both for observability.

**Rationale:** Disabled log or metric collection creates blind spots where failures and security events go undetected.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Insights/diagnosticSettings</li></ul></td><td><ul><li>'enabled_log_category = []'</li><li>'logs_enabled = false'</li><li>'metrics_enabled = false'</li></ul></td><td><ul><li>'logs_enabled = true'</li><li>'metrics_enabled = true'</li><li>'# Enable diagnostic settings for all PaaS resources'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-MON-003
InstrumentationKey detected — use ConnectionString (APPLICATIONINSIGHTS_CONNECTION_STRING) instead.

**Rationale:** InstrumentationKey is deprecated by Microsoft. ConnectionString is the supported integration point and includes region routing.  
**Agents:** `terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.Insights/components</li><li>Microsoft.App/containerApps</li><li>Microsoft.Web/sites</li></ul></td><td><ul><li>'instrumentation_key'</li><li>'instrumentationkey'</li></ul></td><td><ul><li>'connection_string'</li><li>'APPLICATIONINSIGHTS_CONNECTION_STRING'</li><li>'# Use connection_string instead of InstrumentationKey'</li></ul></td></tr>
</tbody>
</table>

<hr />
