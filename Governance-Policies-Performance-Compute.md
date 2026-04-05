# Compute
Governance policies for Compute Optimization

**Domain:** `performance`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Right-sized container resources</td><td>Define CPU/memory based on workload type: API (0.5 CPU/1Gi), worker (0.25 CPU/0.5Gi), data processing (1.0 CPU/2Gi)</td></tr>
<tr><td>Async request-reply pattern</td><td>API returns 202 Accepted with status URL; background worker processes via Service Bus; status endpoint returns progress</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not run long-running operations in HTTP request handlers</td><td>Enqueue to Service Bus and process asynchronously; return 202 Accepted with a status URL</td></tr>
<tr><td>Do not deploy containers or pods without resource limits</td><td>Define explicit CPU and memory requests/limits based on workload profiling</td></tr>
<tr><td>Do not deploy directly to production App Service slot</td><td>Deploy to staging slot, warm up, then swap to production for zero-downtime deployment</td></tr>
<tr><td>Do not use default Azure Functions host.json settings</td><td>Configure timeout, concurrency, batching, and sampling based on workload requirements</td></tr>
</tbody>
</table>

### References

- [Container Apps resource management](https://learn.microsoft.com/azure/container-apps/containers)
- [AKS resource management](https://learn.microsoft.com/azure/aks/developer-best-practices-resource-management)
- [App Service deployment slots](https://learn.microsoft.com/azure/app-service/deploy-staging-slots)
- [Azure Functions host.json reference](https://learn.microsoft.com/azure/azure-functions/functions-host-json)
- [Async request-reply pattern](https://learn.microsoft.com/azure/architecture/patterns/async-request-reply)

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#WAF-PERF-COMP-001">WAF-PERF-COMP-001</a></td><td>Required</td><td>Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues</td></tr>
<tr><td><a href="#WAF-PERF-COMP-002">WAF-PERF-COMP-002</a></td><td>Recommended</td><td>Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments</td></tr>
<tr><td><a href="#WAF-PERF-COMP-003">WAF-PERF-COMP-003</a></td><td>Required</td><td>Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention</td></tr>
<tr><td><a href="#WAF-PERF-COMP-004">WAF-PERF-COMP-004</a></td><td>Required</td><td>Configure Azure Functions timeout, concurrency, and batching settings in host.json</td></tr>
<tr><td><a href="#WAF-PERF-COMP-005">WAF-PERF-COMP-005</a></td><td>Required</td><td>Offload long-running operations to asynchronous processing with queues and background workers</td></tr>
</tbody>
</table>

<hr />

## WAF-PERF-COMP-001
Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues

**Severity:** Required  
**Rationale:** Containers without resource limits can consume all available CPU/memory, starving co-located containers and causing OOM kills  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.ContainerService/managedClusters
- Microsoft.Web/sites
- Microsoft.Compute/virtualMachines

<hr />

## WAF-PERF-COMP-002
Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments

**Severity:** Recommended  
**Rationale:** Per-app scaling prevents a single app from consuming all plan capacity; slots enable blue-green deployments without downtime  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.App/containerApps
- Microsoft.ContainerService/managedClusters
- Microsoft.Web/sites
- Microsoft.Compute/virtualMachines

<hr />

## WAF-PERF-COMP-003
Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention

**Severity:** Required  
**Rationale:** Pods without requests cannot be scheduled efficiently; pods without limits can starve other workloads. Requests drive scheduling, limits prevent starvation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.ContainerService/managedClusters
- Microsoft.Web/sites
- Microsoft.Compute/virtualMachines

<hr />

## WAF-PERF-COMP-004
Configure Azure Functions timeout, concurrency, and batching settings in host.json

**Severity:** Required  
**Rationale:** Default Function settings are not optimized for production; incorrect timeout causes failures, incorrect concurrency causes throttling or resource exhaustion  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps
- Microsoft.ContainerService/managedClusters
- Microsoft.Web/sites
- Microsoft.Compute/virtualMachines

<hr />

## WAF-PERF-COMP-005
Offload long-running operations to asynchronous processing with queues and background workers

**Severity:** Required  
**Rationale:** Synchronous processing of operations > 5 seconds blocks threads, degrades UX, and causes timeout failures. Async processing decouples producers from consumers  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.App/containerApps
- Microsoft.ContainerService/managedClusters
- Microsoft.Web/sites
- Microsoft.Compute/virtualMachines

<hr />
