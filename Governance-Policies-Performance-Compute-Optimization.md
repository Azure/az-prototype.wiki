# Compute Optimization
Governance policies for Compute Optimization

**Domain:** `performance`

### Patterns

| Name | Description |
| ---- | ----------- |
| Right-sized container resources | Define CPU/memory based on workload type: API (0.5 CPU/1Gi), worker (0.25 CPU/0.5Gi), data processing (1.0 CPU/2Gi) |
| Async request-reply pattern | API returns 202 Accepted with status URL; background worker processes via Service Bus; status endpoint returns progress |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not run long-running operations in HTTP request handlers | Enqueue to Service Bus and process asynchronously; return 202 Accepted with a status URL |
| Do not deploy containers or pods without resource limits | Define explicit CPU and memory requests/limits based on workload profiling |
| Do not deploy directly to production App Service slot | Deploy to staging slot, warm up, then swap to production for zero-downtime deployment |
| Do not use default Azure Functions host.json settings | Configure timeout, concurrency, batching, and sampling based on workload requirements |

### References

- [Container Apps resource management](https://learn.microsoft.com/azure/container-apps/containers)
- [AKS resource management](https://learn.microsoft.com/azure/aks/developer-best-practices-resource-management)
- [App Service deployment slots](https://learn.microsoft.com/azure/app-service/deploy-staging-slots)
- [Azure Functions host.json reference](https://learn.microsoft.com/azure/azure-functions/functions-host-json)
- [Async request-reply pattern](https://learn.microsoft.com/azure/architecture/patterns/async-request-reply)

<hr />

### Checks (20)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-001](#WAF-PERF-COMP-001)</span> | Required | Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-001](#WAF-PERF-COMP-001)</span> | Required | Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-001](#WAF-PERF-COMP-001)</span> | Required | Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-001](#WAF-PERF-COMP-001)</span> | Required | Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-002](#WAF-PERF-COMP-002)</span> | Recommended | Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-002](#WAF-PERF-COMP-002)</span> | Recommended | Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-002](#WAF-PERF-COMP-002)</span> | Recommended | Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-002](#WAF-PERF-COMP-002)</span> | Recommended | Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-003](#WAF-PERF-COMP-003)</span> | Required | Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-003](#WAF-PERF-COMP-003)</span> | Required | Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-003](#WAF-PERF-COMP-003)</span> | Required | Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-003](#WAF-PERF-COMP-003)</span> | Required | Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-004](#WAF-PERF-COMP-004)</span> | Required | Configure Azure Functions timeout, concurrency, and batching settings in host.json |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-004](#WAF-PERF-COMP-004)</span> | Required | Configure Azure Functions timeout, concurrency, and batching settings in host.json |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-004](#WAF-PERF-COMP-004)</span> | Required | Configure Azure Functions timeout, concurrency, and batching settings in host.json |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-004](#WAF-PERF-COMP-004)</span> | Required | Configure Azure Functions timeout, concurrency, and batching settings in host.json |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-005](#WAF-PERF-COMP-005)</span> | Required | Offload long-running operations to asynchronous processing with queues and background workers |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-005](#WAF-PERF-COMP-005)</span> | Required | Offload long-running operations to asynchronous processing with queues and background workers |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-005](#WAF-PERF-COMP-005)</span> | Required | Offload long-running operations to asynchronous processing with queues and background workers |
| <span style="text-wrap:nowrap;">[WAF-PERF-COMP-005](#WAF-PERF-COMP-005)</span> | Required | Offload long-running operations to asynchronous processing with queues and background workers |

<hr />

## WAF-PERF-COMP-001
Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues

**Severity:** Required  
**Rationale:** Containers without resource limits can consume all available CPU/memory, starving co-located containers and causing OOM kills  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-PERF-COMP-001
Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues

**Severity:** Required  
**Rationale:** Containers without resource limits can consume all available CPU/memory, starving co-located containers and causing OOM kills  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-PERF-COMP-001
Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues

**Severity:** Required  
**Rationale:** Containers without resource limits can consume all available CPU/memory, starving co-located containers and causing OOM kills  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-PERF-COMP-001
Define explicit CPU and memory resource limits for Container Apps — prevent unbounded resource consumption and noisy neighbor issues

**Severity:** Required  
**Rationale:** Containers without resource limits can consume all available CPU/memory, starving co-located containers and causing OOM kills  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-PERF-COMP-002
Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments

**Severity:** Recommended  
**Rationale:** Per-app scaling prevents a single app from consuming all plan capacity; slots enable blue-green deployments without downtime  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-PERF-COMP-002
Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments

**Severity:** Recommended  
**Rationale:** Per-app scaling prevents a single app from consuming all plan capacity; slots enable blue-green deployments without downtime  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-PERF-COMP-002
Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments

**Severity:** Recommended  
**Rationale:** Per-app scaling prevents a single app from consuming all plan capacity; slots enable blue-green deployments without downtime  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-PERF-COMP-002
Configure App Service per-app scaling and deployment slots for density optimization and zero-downtime deployments

**Severity:** Recommended  
**Rationale:** Per-app scaling prevents a single app from consuming all plan capacity; slots enable blue-green deployments without downtime  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-PERF-COMP-003
Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention

**Severity:** Required  
**Rationale:** Pods without requests cannot be scheduled efficiently; pods without limits can starve other workloads. Requests drive scheduling, limits prevent starvation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-PERF-COMP-003
Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention

**Severity:** Required  
**Rationale:** Pods without requests cannot be scheduled efficiently; pods without limits can starve other workloads. Requests drive scheduling, limits prevent starvation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-PERF-COMP-003
Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention

**Severity:** Required  
**Rationale:** Pods without requests cannot be scheduled efficiently; pods without limits can starve other workloads. Requests drive scheduling, limits prevent starvation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-PERF-COMP-003
Define Kubernetes pod resource requests and limits for AKS workloads — prevent scheduling issues and resource contention

**Severity:** Required  
**Rationale:** Pods without requests cannot be scheduled efficiently; pods without limits can starve other workloads. Requests drive scheduling, limits prevent starvation  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-PERF-COMP-004
Configure Azure Functions timeout, concurrency, and batching settings in host.json

**Severity:** Required  
**Rationale:** Default Function settings are not optimized for production; incorrect timeout causes failures, incorrect concurrency causes throttling or resource exhaustion  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-PERF-COMP-004
Configure Azure Functions timeout, concurrency, and batching settings in host.json

**Severity:** Required  
**Rationale:** Default Function settings are not optimized for production; incorrect timeout causes failures, incorrect concurrency causes throttling or resource exhaustion  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-PERF-COMP-004
Configure Azure Functions timeout, concurrency, and batching settings in host.json

**Severity:** Required  
**Rationale:** Default Function settings are not optimized for production; incorrect timeout causes failures, incorrect concurrency causes throttling or resource exhaustion  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-PERF-COMP-004
Configure Azure Functions timeout, concurrency, and batching settings in host.json

**Severity:** Required  
**Rationale:** Default Function settings are not optimized for production; incorrect timeout causes failures, incorrect concurrency causes throttling or resource exhaustion  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-PERF-COMP-005
Offload long-running operations to asynchronous processing with queues and background workers

**Severity:** Required  
**Rationale:** Synchronous processing of operations > 5 seconds blocks threads, degrades UX, and causes timeout failures. Async processing decouples producers from consumers  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-PERF-COMP-005
Offload long-running operations to asynchronous processing with queues and background workers

**Severity:** Required  
**Rationale:** Synchronous processing of operations > 5 seconds blocks threads, degrades UX, and causes timeout failures. Async processing decouples producers from consumers  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-PERF-COMP-005
Offload long-running operations to asynchronous processing with queues and background workers

**Severity:** Required  
**Rationale:** Synchronous processing of operations > 5 seconds blocks threads, degrades UX, and causes timeout failures. Async processing decouples producers from consumers  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-PERF-COMP-005
Offload long-running operations to asynchronous processing with queues and background workers

**Severity:** Required  
**Rationale:** Synchronous processing of operations > 5 seconds blocks threads, degrades UX, and causes timeout failures. Async processing decouples producers from consumers  
**Agents:** `cloud-architect, app-developer, csharp-developer, python-developer, terraform-agent, bicep-agent`

### Targets

- Microsoft.Compute/virtualMachines

<hr />
