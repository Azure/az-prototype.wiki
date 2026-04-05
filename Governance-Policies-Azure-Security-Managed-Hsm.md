# Managed Hsm
Governance policies for Managed Hsm

**Domain:** `azure-security`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Managed HSM with private endpoint and dual control</td><td>FIPS 140-2 Level 3 HSM with private access, soft delete, purge protection, and role separation</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not deploy HSM with a single administrator</td><td>Specify at least 3 initialAdminObjectIds for quorum-based administration</td></tr>
<tr><td>Do not disable soft delete or purge protection</td><td>Always enable both with softDeleteRetentionInDays set to 90</td></tr>
<tr><td>Do not combine Crypto Officer and Crypto User on the same identity</td><td>Use separate identities for key management (Officer) and key usage (User)</td></tr>
</tbody>
</table>

### References

- [Azure Managed HSM documentation](https://learn.microsoft.com/azure/key-vault/managed-hsm/overview)
- [Managed HSM best practices](https://learn.microsoft.com/azure/key-vault/managed-hsm/best-practices)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-HSM-001">AZ-HSM-001</a></td><td>Required</td><td>Deploy Managed HSM with multiple administrators, RBAC authorization, and no public access</td></tr>
<tr><td><a href="#AZ-HSM-002">AZ-HSM-002</a></td><td>Required</td><td>Enable soft delete with 90-day retention and purge protection</td></tr>
<tr><td><a href="#AZ-HSM-003">AZ-HSM-003</a></td><td>Required</td><td>Download and securely store the security domain immediately after HSM activation</td></tr>
<tr><td><a href="#AZ-HSM-004">AZ-HSM-004</a></td><td>Required</td><td>Separate Crypto Officer and Crypto User roles — enforce dual control</td></tr>
<tr><td><a href="#AZ-HSM-005">AZ-HSM-005</a></td><td>Recommended</td><td>Enable diagnostic logging for all key operations to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-HSM-001
Deploy Managed HSM with multiple administrators, RBAC authorization, and no public access

**Severity:** Required  
**Rationale:** HSM protects the highest-value cryptographic keys; multiple admins prevent lockout, RBAC enables fine-grained control  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.KeyVault/managedHSMs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-hsm</td><td>Private endpoint for Managed HSM to secure key operations</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.managedhsm.azure.net</td><td>Private DNS zone for Managed HSM private endpoint resolution</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-hsm</td><td>Diagnostic settings to route HSM audit logs to Log Analytics for compliance</td></tr>
<tr><td>Microsoft.Authorization/roleAssignments</td><td>Managed HSM Crypto User / Officer</td><td>RBAC local role assignments for key operations — separate Crypto User from Crypto Officer</td></tr>
</tbody>
</table>

<hr />

## AZ-HSM-002
Enable soft delete with 90-day retention and purge protection

**Severity:** Required  
**Rationale:** HSM keys are irrecoverable if permanently deleted; purge protection prevents malicious or accidental permanent deletion  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer`

### Targets

- Microsoft.KeyVault/managedHSMs

<hr />

## AZ-HSM-003
Download and securely store the security domain immediately after HSM activation

**Severity:** Required  
**Rationale:** The security domain is required for disaster recovery; without it, the HSM and its keys are permanently lost  
**Agents:** `cloud-architect, security-reviewer`

### Targets

- Microsoft.KeyVault/managedHSMs

<hr />

## AZ-HSM-004
Separate Crypto Officer and Crypto User roles — enforce dual control

**Severity:** Required  
**Rationale:** Dual control prevents any single identity from both creating and using keys, reducing insider threat risk  
**Agents:** `cloud-architect, security-reviewer`

### Targets

- Microsoft.KeyVault/managedHSMs

<hr />

## AZ-HSM-005
Enable diagnostic logging for all key operations to Log Analytics

**Severity:** Recommended  
**Rationale:** HSM audit logs provide compliance evidence and anomaly detection for cryptographic operations  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-reviewer, monitoring-agent`

### Targets

- Microsoft.KeyVault/managedHSMs

<hr />
