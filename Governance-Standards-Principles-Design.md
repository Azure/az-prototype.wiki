# Design
Universal design principles that all generated code and infrastructure must follow.  These are not suggestions — they are standards.

**Domain:** `principles`

<hr />

### Checks (5)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#STAN-DES-001">STAN-DES-001</a></td><td>Single Responsibility: Every function, method, class, and module must have exactly one responsibility.  If a function does more than one thing, split it.</td></tr>
<tr><td><a href="#STAN-DES-002">STAN-DES-002</a></td><td>DRY (Don't Repeat Yourself): Extract repeated logic into shared functions, modules, or variables. Duplication is acceptable only when the duplicated code serves genuinely different purposes that may evolve independently.</td></tr>
<tr><td><a href="#STAN-DES-003">STAN-DES-003</a></td><td>Open/Closed Principle: Modules and classes should be open for extension but closed for modification.  Use variables, parameters, and composition to allow customization without changing the core implementation.</td></tr>
<tr><td><a href="#STAN-DES-004">STAN-DES-004</a></td><td>Least Privilege: Grant only the minimum permissions required.  Every role assignment, network rule, and access grant should be as narrow as possible.</td></tr>
<tr><td><a href="#STAN-DES-005">STAN-DES-005</a></td><td>Explicit Over Implicit: Be explicit about configuration, dependencies, and behavior. Avoid relying on defaults that may change or on implicit ordering.</td></tr>
</tbody>
</table>

<hr />

## STAN-DES-001
Single Responsibility: Every function, method, class, and module must have exactly one responsibility.  If a function does more than one thing, split it.

**Rationale:** Modular Bicep templates promote reuse and simplify testing of individual components.  
**Agents:** `terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer, react-developer, cloud-architect`

### Examples

- Terraform: one resource per module when the resource has complex configuration
- Application: a function that fetches data should not also format it for display
- Bicep: separate networking resources from compute resources into distinct modules

<hr />

## STAN-DES-002
DRY (Don't Repeat Yourself): Extract repeated logic into shared functions, modules, or variables. Duplication is acceptable only when the duplicated code serves genuinely different purposes that may evolve independently.

**Rationale:** Parameterized configurations allow reuse across environments and prevent hardcoded values.  
**Agents:** `terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer, react-developer`

### Examples

- Terraform: use locals and variables instead of repeating values
- Application: extract common HTTP client setup into a shared utility
- Bicep: use modules for repeated resource patterns

<hr />

## STAN-DES-003
Open/Closed Principle: Modules and classes should be open for extension but closed for modification.  Use variables, parameters, and composition to allow customization without changing the core implementation.

**Rationale:** Parameterized configurations allow reuse across environments and prevent hardcoded values.  
**Agents:** `terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer, react-developer`

### Examples

- Terraform: use variable maps for optional features instead of hard-coded conditionals
- Application: use dependency injection instead of hard-coded implementations

<hr />

## STAN-DES-004
Least Privilege: Grant only the minimum permissions required.  Every role assignment, network rule, and access grant should be as narrow as possible.

**Rationale:** Following established standards ensures consistency, quality, and maintainability across the codebase.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, security-architect`

### Examples

- Use 'Storage Blob Data Reader' instead of 'Contributor' for read-only access
- Scope role assignments to the specific resource, not the resource group

<hr />

## STAN-DES-005
Explicit Over Implicit: Be explicit about configuration, dependencies, and behavior. Avoid relying on defaults that may change or on implicit ordering.

**Rationale:** Externalized configuration supports environment-specific settings without code changes.  
**Agents:** `terraform-agent, bicep-agent, app-developer, csharp-developer, python-developer, react-developer`

### Examples

- Terraform: always set explicit depends_on when resource ordering matters
- Bicep: declare parameter defaults explicitly
- Application: use explicit type annotations and return types

<hr />
