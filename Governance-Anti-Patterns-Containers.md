# Containers
Container Apps, ACR, and container runtime configuration detection

**Domain:** `containers`

<hr />

### Checks (4)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#ANTI-CONT-001">ANTI-CONT-001</a></td><td>Secret in environment variable — use Key Vault references with managed identity instead.</td></tr>
<tr><td><a href="#ANTI-CONT-002">ANTI-CONT-002</a></td><td>Container registry admin user enabled — disable admin and use managed identity with AcrPull role.</td></tr>
<tr><td><a href="#ANTI-CONT-003">ANTI-CONT-003</a></td><td>Container App needs UserAssigned identity (or SystemAssigned,UserAssigned) for ACR image pull — SystemAssigned alone fails on first deploy.</td></tr>
<tr><td><a href="#ANTI-CONT-004">ANTI-CONT-004</a></td><td>Container image uses :latest tag — use a specific version tag or SHA digest for reproducible deployments.</td></tr>
</tbody>
</table>

<hr />

## ANTI-CONT-001
Secret in environment variable — use Key Vault references with managed identity instead.

**Rationale:** Plain environment variables expose secrets in Container App revision metadata and ARM deployment history.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.App/containerApps</li><li>Microsoft.Web/sites</li></ul></td><td><ul><li>'environment_variable'</li><li>'env_var'</li></ul></td><td><ul><li>'secretRef'</li><li>'# Use Key Vault references with managed identity'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-CONT-002
Container registry admin user enabled — disable admin and use managed identity with AcrPull role.

**Rationale:** Admin credentials are shared secrets that cannot be scoped per-service; managed identity with AcrPull provides per-identity audit.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.ContainerRegistry/registries</li></ul></td><td><ul><li>'admin_user_enabled = true'</li><li>'adminUserEnabled = true'</li></ul></td><td><ul><li>'admin_user_enabled = false'</li><li>'adminUserEnabled = false'</li><li>'# Use managed identity with AcrPull role assignment'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-CONT-003
Container App needs UserAssigned identity (or SystemAssigned,UserAssigned) for ACR image pull — SystemAssigned alone fails on first deploy.

**Rationale:** SystemAssigned identity alone causes image pull failures on first provision because the identity doesn't exist when ACR pull is attempted.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.App/containerApps</li></ul></td><td><ul><li>'microsoft.app/containerapps'</li></ul></td><td><ul><li>'type = "SystemAssigned, UserAssigned"'</li><li>'identity.userAssignedIdentities'</li></ul></td></tr>
</tbody>
</table>

<hr />

## ANTI-CONT-004
Container image uses :latest tag — use a specific version tag or SHA digest for reproducible deployments.

**Rationale:** The :latest tag is mutable and non-deterministic — different nodes may pull different images, causing inconsistent behavior.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<table>
<thead>
<tr>
<th>Services</th><th>Triggers On</th><th>Correct Patterns</th>
</tr>
</thead>
<tbody>
<tr><td><ul><li>Microsoft.App/containerApps</li><li>Microsoft.ContainerRegistry/registries</li></ul></td><td><ul><li>':latest'</li><li>'image:latest'</li></ul></td><td><ul><li>'image = "myregistry.azurecr.io/myapp:v1.2.3"'</li><li>'image = "myregistry.azurecr.io/myapp@sha256:abc123"'</li></ul></td></tr>
</tbody>
</table>

<hr />
