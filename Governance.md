# Governance

## Overview

The governance system consists of three independent subsystems that work together to ensure generated code meets quality, security, and architectural standards:

| System | Purpose | When Applied | User Action |
|--------|---------|-------------|-------------|
| **Policies** | Guide agents during generation | Injected into agent system prompts before AI calls | Automatic (agents follow rules) |
| **Anti-Patterns** | Detect issues in generated output | Scanned after code generation | Accept / Override / Regenerate |
| **Standards** | Prescriptive design principles | Injected into agent system prompts | Automatic (agents follow principles) |

These three systems are intentionally separate:

- **Policies** are constraints -- "generate code this way"
- **Anti-patterns** are detectors -- "we spotted this problem in the output"
- **Standards** are guidance -- "here is how to build well"

## Policies

### Purpose

Policies are YAML documents (`*.policy.yaml`) that describe governance rules, implementation patterns, anti-patterns, and references. They are injected into agent system prompts so the AI follows them during code generation. Required rules use "MUST" language; recommended rules use "SHOULD".

### Categories

Policies are organized into three directories with 13 files containing 58 rules total:

**Security** (4 files):

| File | Services |
|------|----------|
| `authentication.policy.yaml` | Authentication patterns |
| `data-protection.policy.yaml` | Data protection rules |
| `managed-identity.policy.yaml` | Managed identity requirements |
| `network-isolation.policy.yaml` | Network isolation patterns |

**Azure** (8 files):

| File | Services |
|------|----------|
| `app-service.policy.yaml` | App Service |
| `container-apps.policy.yaml` | Container Apps |
| `cosmos-db.policy.yaml` | Cosmos DB |
| `functions.policy.yaml` | Azure Functions |
| `key-vault.policy.yaml` | Key Vault |
| `monitoring.policy.yaml` | Azure Monitor |
| `sql-database.policy.yaml` | SQL Database |
| `storage.policy.yaml` | Storage Accounts |

**Integration** (1 file):

| File | Services |
|------|----------|
| `apim-to-container-apps.policy.yaml` | API Management + Container Apps |

### Policy Structure

Each policy file follows a schema (`policy.schema.json`) with these sections:

- **metadata** -- name, category, services list, last reviewed date
- **rules** -- id, severity (required/recommended/optional), description, rationale, applies_to (agent list)
- **patterns** -- named implementation patterns with examples
- **anti_patterns** -- things to avoid with "instead" alternatives
- **references** -- links to documentation

**Example policy file** (`.prototype/policies/my-storage.policy.yaml`):

```yaml
apiVersion: v1
kind: policy

metadata:
  name: storage-encryption
  category: security
  services: [storage]
  last_reviewed: "2026-01-15"

rules:
  - id: SE-001
    severity: required
    description: "All storage accounts MUST use customer-managed keys (CMK) for encryption"
    rationale: "Organization policy requires CMK for data sovereignty compliance"
    applies_to: [terraform-agent, bicep-agent]
    template_check:
      scope: [storage]
      require_config: [customer_managed_key]
      error_message: "Storage account '{service_name}' must configure customer-managed key encryption"

  - id: SE-002
    severity: recommended
    description: "Storage accounts SHOULD enable infrastructure encryption (double encryption)"
    rationale: "Provides defense-in-depth with two layers of encryption"
    applies_to: []  # Empty = applies to all agents

patterns:
  - name: "CMK with Key Vault"
    description: "Configure storage account with customer-managed key from Key Vault"
    example: |
      resource "azurerm_storage_account" "main" {
        name                     = "stmyapp001"
        account_tier             = "Standard"
        account_replication_type = "GRS"

        identity { type = "SystemAssigned" }

        customer_managed_key {
          key_vault_key_id = azurerm_key_vault_key.storage.id
        }
      }

anti_patterns:
  - description: "Do not use storage account access keys for application authentication"
    instead: "Use managed identity with Storage Blob Data Contributor role assignment"
  - description: "Do not set allow_blob_public_access = true"
    instead: "Keep public access disabled; use SAS tokens or managed identity for access"

references:
  - title: "Azure Storage encryption with customer-managed keys"
    url: "https://learn.microsoft.com/azure/storage/common/customer-managed-keys-overview"
```

### How Policies Are Enforced

Policies are enforced via the **governor agent** using embedding-based semantic retrieval. The governor replaces the previous approach of injecting all policies (~40KB) into every agent's system prompt.

#### Governor Agent

The `governor` is a built-in agent with two modes:

1. **`brief(task_description)`** -- Retrieves the top-K most relevant policy rules using semantic similarity (sentence-transformers embeddings) and formats them as a concise ~1-2KB directive set. This brief is injected into the working agent's system prompt via `set_governor_brief()`, replacing the full policy dump. No AI call is needed -- retrieval and formatting are code-level operations.

2. **`review(output_text)`** -- After code is generated, the governor reviews it against the full policy set using parallel chunked AI evaluation (ThreadPoolExecutor with max_workers=2). Each batch of 3-4 policies is evaluated against the output in parallel, and violations are accumulated.

#### Embedding Infrastructure

**Pre-computed neural embeddings** are generated at build time using `sentence-transformers` (`all-MiniLM-L6-v2`) and shipped inside the wheel as `policy_vectors.json`. At runtime, only pure-Python cosine similarity is needed -- no `torch` or `sentence-transformers` required on the user's machine. This ensures compatibility with Azure CLI's 32-bit Windows Python.

The build pipeline runs `scripts/compute_embeddings.py` before wheel construction (in `build.sh`, `build.bat`, and all CI/CD workflows).

**Fallback chain** at runtime:
1. **Pre-computed vectors** (instant, no deps) -- loaded from the shipped `policy_vectors.json`
2. **Project cache** -- `.prototype/governance/policy_embeddings.json` (for custom policies)
3. **Live computation** -- TF-IDF (always available) or neural (if `sentence-transformers` installed)

**For non-Windows users** who want neural embeddings for custom policies:

```bash
pip install sentence-transformers
```

When installed, custom policies added to `.prototype/policies/` are embedded with the neural model. On Windows (or when not installed), TF-IDF is used for custom policies.

#### Stage Integration

- **Design stage**: Governor produces a brief for the architect agent's context. The biz-analyst discovery conversation does not need governance -- it's about understanding requirements.
- **Build stage**: Pre-brief before each IaC/app generation, post-review of generated code.
- **Deploy stage**: Pre-deploy review of the deployment plan.

#### PolicyEngine

The `PolicyEngine` class loads all `*.policy.yaml` files from two locations:

1. Built-in policies shipped with the extension (`governance/policies/`)
2. Project-local policies in `.prototype/policies/` (overrides and additions)

The engine provides `list_policies()` for the governor's index building, and `resolve()` / `format_for_prompt()` for backward compatibility.

Policies can be validated for schema compliance:

```
python -m azext_prototype.governance.policies.validate --dir azext_prototype/governance/policies/ --strict
```

### User-Defined Policies

Users can add project-specific policies by placing `*.policy.yaml` files in `.prototype/policies/` within their project directory. These are loaded alongside built-in policies. If a user policy has the same name as a built-in policy, both are loaded (they stack rather than replace).

## Anti-Patterns

### Purpose

Anti-patterns are post-generation detectors. After an agent generates code, the anti-pattern scanner checks the output for known bad patterns. Unlike policies (which guide generation), anti-patterns flag issues that slipped through. They are independent from policies -- some anti-patterns correlate with policy rules, many do not.

### Domains

There are 10 domain YAML files containing 39 checks total:

| Domain | File | Focus |
|--------|------|-------|
| Security | `security.yaml` | Hardcoded secrets, overly permissive access |
| Networking | `networking.yaml` | Public endpoints, missing firewalls |
| Authentication | `authentication.yaml` | Connection strings, missing managed identity |
| Storage | `storage.yaml` | Public blob access, missing encryption |
| Containers | `containers.yaml` | Privileged containers, exposed ports |
| Encryption | `encryption.yaml` | Missing TLS, unencrypted data at rest |
| Monitoring | `monitoring.yaml` | Missing diagnostics, no alerting |
| Cost | `cost.yaml` | Over-provisioned SKUs, missing autoscale |
| Completeness | `completeness.yaml` | Missing outputs, incomplete modules, hardcoded upstream names |
| Terraform Structure | `terraform_structure.yaml` | Unused azurerm/random providers, azapi v1.x versions, non-deterministic uuid(), jsondecode on v2.x, azurerm resource usage |

### Detection Mechanism

Each anti-pattern check consists of:

- **search_patterns** -- Substrings to look for (case-insensitive)
- **safe_patterns** -- Substrings that exempt the match (if present, the check passes)
- **warning_message** -- Human-readable warning displayed to the user

The scanner tests each `search_pattern` against the generated text. If a match is found and no `safe_pattern` is present, the warning is emitted.

### Creating Custom Anti-Patterns

Add a YAML file to `.prototype/anti_patterns/` (or the built-in `governance/anti_patterns/` directory):

```yaml
# .prototype/anti_patterns/org-standards.yaml
domain: organization
description: Organization-specific anti-pattern checks

patterns:
  - search_patterns:
      - "Standard_D"
      - "Standard_E"
    safe_patterns:
      - "Standard_D2s_v5"    # This specific SKU is approved
    warning_message: >-
      Non-approved VM SKU detected. Our organization only approves
      D2s_v5 and B-series VMs for POC workloads. Use B-series for
      dev/test or request an exception.

  - search_patterns:
      - "westus"
      - "westus2"
    safe_patterns: []
    warning_message: >-
      West US region detected. Organization policy requires all POC
      resources to deploy to East US 2 for data residency compliance.

  - search_patterns:
      - "public_network_access_enabled = true"
      - "public_network_access: Enabled"
    safe_patterns:
      - "# public access required for"   # Explicit exception comment
    warning_message: >-
      Public network access is enabled. All resources should use
      private endpoints. Add a justification comment if public
      access is required.
```

### API

The anti-patterns module exposes three functions:

- `load(directory=None)` -- Load all anti-pattern YAML files (cached after first call). Returns `list[AntiPatternCheck]`.
- `scan(text)` -- Scan text for anti-pattern matches. Returns `list[str]` of warning messages (empty means clean).
- `reset_cache()` -- Clear the module-level cache (used in tests and when reloading).

### User Response

When anti-pattern violations are detected during the build stage, the user is presented with three options through the PolicyResolver:

1. **Accept** -- Accept the compliant alternative recommended by the system
2. **Override** -- Keep the generated code as-is, providing a justification
3. **Regenerate** -- Send the violation back to the agent with fix instructions

## Standards

### Purpose

Standards are curated design principles and reference patterns created by developers and architects. They describe *how to build well* -- prescriptive guidance rather than constraints (policies) or detection (anti-patterns).

### Categories

There are 6 YAML files containing 38 principles organized into four categories:

**Principles** -- General design and coding standards:

| File | Content |
|------|---------|
| `principles/design.yaml` | Architectural design principles |
| `principles/coding.yaml` | Code quality and style principles |

**Application** -- Language and framework patterns:

| File | Content |
|------|---------|
| `application/dotnet.yaml` | .NET application patterns |
| `application/python.yaml` | Python application patterns |

**Terraform** -- IaC module patterns:

| File | Content |
|------|---------|
| `terraform/modules.yaml` | Terraform module standards (TF-001 through TF-010) |

**Bicep** -- IaC module patterns:

| File | Content |
|------|---------|
| `bicep/modules.yaml` | Bicep module standards (BCP-001 through BCP-008) |

### Standards Structure

Each standards YAML file contains:

- **domain** -- Name of the standards domain
- **category** -- Category path (e.g., "principles", "terraform")
- **description** -- What the standards cover
- **principles** -- List of principles, each with:
  - **id** -- Unique identifier (e.g., "TF-006")
  - **name** -- Short name
  - **description** -- Detailed description
  - **applies_to** -- List of agent names this principle targets (empty means all)
  - **examples** -- Example implementations

### Creating Custom Standards

Add a YAML file to `.prototype/standards/` (organized by category subdirectory):

```yaml
# .prototype/standards/organization/api-design.yaml
domain: API Design Standards
category: organization
description: >-
  Organization-specific API design standards for all generated
  application code and API definitions.

principles:
  - id: API-001
    name: Consistent Error Responses
    description: >-
      All APIs must return errors in the RFC 7807 Problem Details format.
      Include type, title, status, detail, and instance fields.
      Never expose stack traces or internal error details.
    applies_to:
      - app-developer
    examples:
      - |
        # Python (FastAPI)
        @app.exception_handler(RequestValidationError)
        async def validation_handler(request, exc):
            return JSONResponse(
                status_code=422,
                content={
                    "type": "https://api.contoso.com/errors/validation",
                    "title": "Validation Error",
                    "status": 422,
                    "detail": str(exc),
                    "instance": str(request.url),
                },
            )

  - id: API-002
    name: Health Check Endpoint
    description: >-
      Every API must expose a /health endpoint that returns 200 OK
      with dependency status. Include checks for database, cache,
      and external service connectivity.
    applies_to:
      - app-developer
      - cloud-architect
    examples:
      - "GET /health -> { \"status\": \"healthy\", \"dependencies\": { \"db\": \"ok\", \"cache\": \"ok\" } }"

  - id: API-003
    name: API Versioning
    description: >-
      All APIs must use URL path versioning (e.g., /api/v1/resources).
      Never use header-based versioning for POC simplicity.
    applies_to:
      - app-developer
    examples:
      - "/api/v1/orders, /api/v2/orders"
```

Standards placed in `.prototype/standards/` are loaded alongside built-in standards and injected into agent system prompts automatically.

### Integration with Agents

Standards are injected into agent system prompts via the `_include_standards` flag on `BaseAgent`. The `format_for_prompt()` function loads all standards and formats them as structured text under a "## Design Standards" heading.

**Agents that include standards** (default `_include_standards = True`):

- `cloud-architect`
- `terraform-agent`
- `bicep-agent`
- `app-developer`
- `security-reviewer`
- `monitoring-agent`

**Agents that exclude standards** (`_include_standards = False`):

- `cost-analyst`
- `qa-engineer`
- `doc-agent`
- `project-manager`
- `biz-analyst`

The exclusion is intentional: agents focused on analysis, documentation, or coordination do not need prescriptive code generation guidance.

### API

The standards module exposes:

- `load(directory=None)` -- Load all standards YAML files recursively (cached). Returns `list[Standard]`.
- `format_for_prompt(agent_name=None, category=None)` -- Format standards as text for system prompt injection. Optionally filter by agent name or category.
- `reset_cache()` -- Clear the module-level cache.

## PolicyResolver

The `PolicyResolver` provides the conversational UX during the build stage for handling governance violations. It sits between agent code generation and file output.

### Flow

1. After an agent generates code, `PolicyResolver.check_and_resolve()` runs the governance post-check.
2. If violations are found, each violation is displayed to the user with context.
3. The user chooses one of three actions:
   - **Accept** -- Use the compliant alternative
   - **Override** -- Keep the original code, providing a justification that is recorded
   - **Regenerate** -- Send the code back to the agent with fix instructions appended
4. Resolutions are persisted to `BuildState` for audit trail.

The `--auto-accept` flag on `az prototype build` automatically accepts the default recommendation for all policy violations, bypassing the interactive prompts.

### Resolution Record

Each resolution is stored as a `PolicyResolution` with:

- `rule_id` -- The policy rule or anti-pattern that was violated
- `action` -- "accept", "override", or "regenerate"
- `justification` -- User-provided reason (for overrides)
- `violation_text` -- The original violation description

See also: [Agent System](Agent-System) for how agents declare governance awareness, and [Stage: Build](Stage-Build) for how the PolicyResolver fits into the build pipeline.
