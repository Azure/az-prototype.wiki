# Design Standards

Design standards are injected into agent system messages to guide code quality. They cover design principles, coding conventions, and IaC module patterns.

**6 documents, 38 principles**

---

## Application

#### Dotnet
| ID | Principle | Rationale |
|-----|-----------|-----------|
| STAN-CS-001 | Use Azure SDK with DefaultAzureCredential | Always use DefaultAzureCredential from Azure.Identity for authenticating to Azure services.  This wo |
| STAN-CS-002 | Complete Project Structure | Every generated .NET app must include a .csproj file with all NuGet PackageReferences, a Program.cs  |
| STAN-CS-003 | Azure Functions Isolated Worker Model | All C# Azure Functions must target the .NET isolated worker model using Microsoft.Azure.Functions.Wo |
| STAN-CS-004 | Configuration via appsettings.json | Use IConfiguration with appsettings.json for all configuration. Never hardcode endpoints, connection |
| STAN-CS-005 | Dependency Injection | Use IServiceCollection for DI registration.  All services, repositories, and Azure SDK clients must  |

---

#### Python
| ID | Principle | Rationale |
|-----|-----------|-----------|
| STAN-PY-001 | Use Azure SDK with DefaultAzureCredential | Always use DefaultAzureCredential from azure-identity for authenticating to Azure services.  This wo |
| STAN-PY-002 | Project Structure | Python projects must have a clear structure: src/ for application code, tests/ for tests, requiremen |
| STAN-PY-003 | Configuration via Environment Variables | Use environment variables for all configuration (loaded via os.environ or a settings class).  Never  |
| STAN-PY-004 | Async for I/O-Bound Operations | Use async/await for HTTP handlers, database queries, and external API calls.  Synchronous I/O blocks |
| STAN-PY-005 | Type Annotations | Use type annotations on all function signatures and return types. This enables IDE support, document |

---

## IaC

#### Bicep
| ID | Principle | Rationale |
|-----|-----------|-----------|
| STAN-BCP-001 | Standard File Layout | Bicep templates must follow a consistent ordering: targetScope (if needed), parameters, variables, r |
| STAN-BCP-002 | Parameter Conventions | All parameters must have @description decorators and type annotations.  Use camelCase for parameter  |
| STAN-BCP-003 | Module Composition | Use Bicep modules for logical grouping of related resources. The main.bicep file should orchestrate  |
| STAN-BCP-004 | Resource Naming via Variables | Define resource names in variables using a consistent naming pattern.  Never hardcode resource names |
| STAN-BCP-005 | Output Important Values | Output resource IDs, endpoints, and principal IDs that downstream modules or deployment scripts will |
| STAN-BCP-006 | Cross-Stage Dependencies via Parameters | Multi-stage deployments MUST pass prior-stage resource references as parameters. NEVER hardcode reso |
| STAN-BCP-007 | Complete and Robust deploy.sh | Every stage MUST include a deploy.sh that is syntactically complete and runnable. It must use set -e |
| STAN-BCP-008 | Companion Resources for Disabled Auth | When disabling local/key-based auth on any service, the SAME stage MUST also create: (1) a user-assi |

---

#### Terraform
| ID | Principle | Rationale |
|-----|-----------|-----------|
| STAN-TF-001 | Standard File Layout | Every Terraform module must use the standard file layout: main.tf (resources only), variables.tf (in |
| STAN-TF-002 | Variable Conventions | All variables must have a description and a type constraint. Use snake_case for variable names.  Pro |
| STAN-TF-003 | Resource Naming via Locals | Define resource names in a locals block using a consistent naming pattern.  Never hardcode resource  |
| STAN-TF-004 | One Resource Type Per File for Complex Modules | When a module manages more than 5 resources, split logically related resources into separate files ( |
| STAN-TF-005 | Use Data Sources for Existing Resources | Reference existing resources (resource groups, VNets, identities) via data sources, not by hardcodin |
| STAN-TF-006 | Cross-Stage Dependencies via Remote State | Multi-stage deployments MUST use terraform_remote_state data sources to read outputs from prior stag |
| STAN-TF-007 | Consistent Backend Configuration | Backend configuration must be consistent across all stages.  For POC deployments, use local state (n |
| STAN-TF-008 | Complete Stage Outputs | Every stage's outputs.tf MUST export all resource names, IDs, and endpoints that ANY downstream stag |
| STAN-TF-009 | Complete and Robust deploy.sh | Every stage MUST include a deploy.sh that is syntactically complete and runnable. It must use set -e |
| STAN-TF-010 | Companion Resources for Disabled Auth | When disabling local/key-based authentication on any service (local_authentication_disabled = true,  |

---

## Principles

#### Coding
| ID | Principle | Rationale |
|-----|-----------|-----------|
| STAN-CODE-001 | Meaningful Names | Use descriptive, intention-revealing names for variables, functions, resources, and modules.  Avoid  |
| STAN-CODE-002 | Small Functions | Functions should be short and focused.  If a function exceeds roughly 30 lines, it likely does too m |
| STAN-CODE-003 | Error Handling at Boundaries | Handle errors at system boundaries (user input, external APIs, file I/O).  Internal code should trus |
| STAN-CODE-004 | Consistent Module Structure | Terraform modules should follow a consistent file layout: main.tf, variables.tf, outputs.tf, locals. |
| STAN-CODE-005 | Parameterize, Don't Hard-Code | All environment-specific values (names, regions, SKUs, IP ranges) must be parameterized via variable |

---

#### Design
| ID | Principle | Rationale |
|-----|-----------|-----------|
| STAN-DES-001 | Single Responsibility | Every function, method, class, and module must have exactly one responsibility.  If a function does  |
| STAN-DES-002 | DRY (Don't Repeat Yourself) | Extract repeated logic into shared functions, modules, or variables. Duplication is acceptable only  |
| STAN-DES-003 | Open/Closed Principle | Modules and classes should be open for extension but closed for modification.  Use variables, parame |
| STAN-DES-004 | Least Privilege | Grant only the minimum permissions required.  Every role assignment, network rule, and access grant  |
| STAN-DES-005 | Explicit Over Implicit | Be explicit about configuration, dependencies, and behavior. Avoid relying on defaults that may chan |

---
