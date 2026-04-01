# Coding

Code quality standards for generated application and infrastructure code.

**5 principles**

---

| ID | Principle | Rationale |
|-----|-----------|-----------|
| STAN-CODE-001 | Meaningful Names | Use descriptive, intention-revealing names for variables, functions, resources, and modules.  Avoid  |
| STAN-CODE-002 | Small Functions | Functions should be short and focused.  If a function exceeds roughly 30 lines, it likely does too m |
| STAN-CODE-003 | Error Handling at Boundaries | Handle errors at system boundaries (user input, external APIs, file I/O).  Internal code should trus |
| STAN-CODE-004 | Consistent Module Structure | Terraform modules should follow a consistent file layout: main.tf, variables.tf, outputs.tf, locals. |
| STAN-CODE-005 | Parameterize, Don't Hard-Code | All environment-specific values (names, regions, SKUs, IP ranges) must be parameterized via variable |

### STAN-CODE-001: Meaningful Names

Use descriptive, intention-revealing names for variables, functions, resources, and modules.  Avoid abbreviations unless they are universally understood (e.g., HTTP, URL, ID).

**Applies to**: `terraform-agent`, `bicep-agent`, `app-developer`

**Examples**:

- Use 'storage_account' not 'sa'; 'container_registry' not 'cr'
- Use 'get_user_by_email()' not 'get_u()'

---

### STAN-CODE-002: Small Functions

Functions should be short and focused.  If a function exceeds roughly 30 lines, it likely does too much and should be split.

**Applies to**: `app-developer`

**Examples**:

- Split 'process_order()' into 'validate_order()', 'calculate_total()', 'save_order()'

---

### STAN-CODE-003: Error Handling at Boundaries

Handle errors at system boundaries (user input, external APIs, file I/O).  Internal code should trust its contracts.

**Applies to**: `app-developer`

**Examples**:

- Validate API request payloads at the controller layer, not in every function
- Wrap external HTTP calls in try/except, not internal method calls

---

### STAN-CODE-004: Consistent Module Structure

Terraform modules should follow a consistent file layout: main.tf, variables.tf, outputs.tf, locals.tf, providers.tf. Bicep modules should separate parameters, resources, and outputs.

**Applies to**: `terraform-agent`, `bicep-agent`

**Examples**:

- Terraform: variables.tf for inputs, main.tf for resources, outputs.tf for outputs
- Bicep: param block at top, resource declarations, output block at bottom

---

### STAN-CODE-005: Parameterize, Don't Hard-Code

All environment-specific values (names, regions, SKUs, IP ranges) must be parameterized via variables or parameters.  Never embed environment-specific values in resource definitions.

**Applies to**: `terraform-agent`, `bicep-agent`, `app-developer`

**Examples**:

- Terraform: use var.location not 'eastus' in resource blocks
- Bicep: use param location string not 'eastus'
- Application: use environment variables or config files, not inline strings

---
