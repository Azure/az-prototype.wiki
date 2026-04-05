# Functions
Governance policies for Functions

**Domain:** `azure-web`

### Patterns

| Name | Description |
| ---- | ----------- |
| Function App with managed identity and Key Vault references | Standard Function App deployment with identity-based storage, Key Vault secret references, and monitoring |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not store connection strings in Function App Settings as plaintext | Use Key Vault references: @Microsoft.KeyVault(SecretUri=...) |
| Do not use Consumption plan when VNet integration is required | Use Premium plan (EP1+) or App Service plan for VNet-integrated functions |
| Do not use in-process model for C# functions | Use isolated worker model with Microsoft.Azure.Functions.Worker.Sdk |

### References

- [Azure Functions security](https://learn.microsoft.com/azure/azure-functions/security-concepts)
- [Functions networking options](https://learn.microsoft.com/azure/azure-functions/functions-networking-options)
- [Functions isolated worker model](https://learn.microsoft.com/azure/azure-functions/dotnet-isolated-process-guide)
- [WAF: Azure Functions service guide](https://learn.microsoft.com/azure/well-architected/service-guides/azure-functions)
- [Functions error handling and retries](https://learn.microsoft.com/azure/azure-functions/functions-bindings-error-pages)
- [Functions reliability](https://learn.microsoft.com/azure/reliability/reliability-functions)

<hr />

### Checks (9)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-FN-001](#AZ-FN-001)</span> | Required | Create Azure Functions app with HTTPS-only, TLS 1.2, managed identity, and Key Vault references |
| <span style="text-wrap:nowrap;">[AZ-FN-002](#AZ-FN-002)</span> | Required | C# Azure Functions must use the isolated worker model (not in-process) |
| <span style="text-wrap:nowrap;">[AZ-FN-003](#AZ-FN-003)</span> | Recommended | Use Consumption plan for event-driven, variable workloads; Premium for VNet or sustained load |
| <span style="text-wrap:nowrap;">[AZ-FN-004](#AZ-FN-004)</span> | Recommended | Enable Application Insights for function monitoring and distributed tracing |
| <span style="text-wrap:nowrap;">[AZ-FN-005](#AZ-FN-005)</span> | Recommended | Use durable functions or Service Bus for long-running orchestrations |
| <span style="text-wrap:nowrap;">[AZ-FN-006](#AZ-FN-006)</span> | Recommended | Use Premium plan (EP1+) or Flex Consumption when VNet integration is required |
| <span style="text-wrap:nowrap;">[AZ-FN-007](#AZ-FN-007)</span> | Recommended | Enable availability zone support for critical function apps |
| <span style="text-wrap:nowrap;">[AZ-FN-008](#AZ-FN-008)</span> | Recommended | Configure automatic retries for transient errors on function triggers |
| <span style="text-wrap:nowrap;">[AZ-FN-009](#AZ-FN-009)</span> | Recommended | Enable diagnostic settings to Log Analytics workspace |

<hr />

## AZ-FN-001
Create Azure Functions app with HTTPS-only, TLS 1.2, managed identity, and Key Vault references

**Severity:** Required  
**Rationale:** Baseline security configuration prevents cleartext transmission, enables identity-based access, and eliminates secret sprawl  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-FN-002
C# Azure Functions must use the isolated worker model (not in-process)

**Severity:** Required  
**Rationale:** In-process model is deprecated; isolated worker provides better performance, dependency isolation, and long-term support  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-FN-003
Use Consumption plan for event-driven, variable workloads; Premium for VNet or sustained load

**Severity:** Recommended  
**Rationale:** Consumption plan has cold starts but costs nothing at idle; Premium (EP1+) provides VNet integration  
**Agents:** `cloud-architect, cost-analyst`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-FN-004
Enable Application Insights for function monitoring and distributed tracing

**Severity:** Recommended  
**Rationale:** Functions are inherently distributed — observability is critical for debugging  
**Agents:** `cloud-architect, terraform-agent, bicep-agent, monitoring-agent, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-FN-005
Use durable functions or Service Bus for long-running orchestrations

**Severity:** Recommended  
**Rationale:** Regular functions have a 5-10 minute timeout; durable functions handle complex workflows  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-FN-006
Use Premium plan (EP1+) or Flex Consumption when VNet integration is required

**Severity:** Recommended  
**Rationale:** WAF Security: Consumption plan does not support VNet integration or private endpoints; Premium/Flex Consumption provides private networking and prewarmed instances to minimize cold starts  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-FN-007
Enable availability zone support for critical function apps

**Severity:** Recommended  
**Rationale:** WAF Reliability: Zone-redundant deployment provides protection against datacenter-level failures through automatic failover across availability zones  
**Agents:** `cloud-architect, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-FN-008
Configure automatic retries for transient errors on function triggers

**Severity:** Recommended  
**Rationale:** WAF Reliability: Automatic retries reduce the likelihood of data loss or interruption from transient failures, improving reliability without custom code  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## AZ-FN-009
Enable diagnostic settings to Log Analytics workspace

**Severity:** Recommended  
**Rationale:** Captures function execution logs, errors, and performance metrics  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-function-app</span> | Diagnostic settings for Function App to Log Analytics |

<hr />
