# Stage: Build

## Overview

The build stage (`az prototype build`) generates infrastructure-as-code (Terraform or Bicep) and application code from the architecture produced by the [design stage](Stage-Design). It uses an AI-driven, multi-agent pipeline that matches workload templates, derives a dependency-ordered deployment plan, generates code stage by stage, enforces governance policies interactively, runs an automatic QA remediation loop, and presents a review session for iterative refinement.

The build session follows the same interactive conversational pattern as the design stage: bordered prompts, progress spinners, slash commands, and natural-language intent detection.

All work is delegated to specialized agents (cloud-architect, terraform-agent, bicep-agent, app-developer, qa-engineer, doc-agent) via the agent registry. The build stage does not perform substantive code generation itself -- it orchestrates agent execution.

## Command

```
az prototype build [--scope {all,infra,apps,db,docs}]
                   [--dry-run]
                   [--status]
                   [--reset]
                   [--auto-accept]
                   [--json]
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `--scope` | enum | `all` | Controls what to build. Values: `all` (everything), `infra` (IaC only), `apps` (application code only), `db` (data layer only), `docs` (documentation only). |
| `--dry-run` | flag | off | Preview what would be generated without writing any files to disk. Returns a `{"status": "dry-run"}` result. |
| `--status` / `-s` | flag | off | Show current build progress (stages completed, pending, files generated) without starting a session. |
| `--reset` | flag | off | Clear existing build state (`.prototype/state/build.yaml`) and start fresh. |
| `--auto-accept` | flag | off | Automatically accept the default recommendation for policy violations and standards conflicts, bypassing the interactive resolution prompt. |
| `--json` / `-j` | flag | off | Output machine-readable JSON instead of formatted display. |

## 6-Phase Workflow

### Phase 1: Template Matching

The session begins by checking whether any workload templates match the design architecture. Templates are optional starting points -- the build can proceed entirely from the architecture without them. When templates are matched, they provide scaffolding patterns that accelerate code generation.

Template matching scores by service overlap (with a >30% threshold). The `templates_used` field in build state is an array and may be empty.

### Phase 2: Deployment Plan Generation

The cloud-architect agent analyzes the design architecture and derives a fine-grained, dependency-ordered list of deployment stages. Each stage carries:

- `stage` -- numeric order
- `name` -- human-readable stage name
- `dir` -- output directory for generated code
- `category` -- determines which agent generates the code:
  - `infra` -- Terraform/Bicep agent (Azure resource provisioning)
  - `app` -- App Developer agent (source code, Dockerfiles, deploy scripts)
  - `data` -- Terraform/Bicep agent (data service infrastructure)
  - `integration` -- Terraform/Bicep agent (integration services)
  - `docs` -- Documentation agent (architecture and deployment docs)
- `services` -- Azure services involved
- `computed_name` -- resource name computed by the naming strategy
- `resource_type` -- Azure resource type
- `sku` -- target SKU

The deployment plan has three branches on re-entry:

- **Branch A (first build)**: Derive a fresh plan and save a design snapshot.
- **Branch B (design changed)**: Detect changes since the last build. If changes are significant, re-derive the entire plan. Otherwise, apply targeted updates -- remove deleted stages, add new ones, mark modified stages as stale for regeneration.
- **Branch C (no changes)**: Resume from existing plan. If all stages are already generated, skip directly to the review loop.

### Phase 3: Staged Code Generation

For each pending stage in the deployment plan, the session:

1. Selects the appropriate agent based on stage category and IaC tool (terraform-agent, bicep-agent, app-developer, or doc-agent).
2. Invokes the agent with the architecture context, the stage definition, and any template scaffolding.
3. Parses the generated output into discrete files using the file block parser.
4. Writes the files to the stage's output directory.
5. Runs governance policy checks on the generated content (see [Policy Enforcement](#policy-enforcement) below).
6. Persists progress to build state after each stage, enabling re-entrant builds.

### Phase 4: QA Review and Automatic Remediation

After all stages are generated, the qa-engineer agent performs a cross-cutting review of all generated code. If issues are found:

1. `_identify_affected_stages()` maps QA findings to specific deployment stages (via the architect agent, with regex fallback).
2. Affected stages are regenerated with QA findings appended as fix instructions to the agent prompt.
3. After remediation, QA re-reviews the remediated code and reports only remaining issues.
4. The cycle repeats up to a maximum of 2 remediation attempts per stage (`_MAX_STAGE_REMEDIATION_ATTEMPTS`).

Knowledge contributions are made from the final QA output (after remediation completes).

### Phase 5: Build Report

A structured summary is generated covering:

- Total files generated
- Stages completed (with names and directories)
- Policy violations encountered and their resolutions
- Resources created (for telemetry)

### Phase 6: Interactive Review Loop

The session enters a conversational loop where the user can:

- Review generated code
- Request regeneration of specific stages
- Use slash commands: `/status`, `/stages`, `/files`, `/policy`, `/describe`, `/help`
- Type natural language requests (interpreted via intent classification)
- Type `done`, `finish`, `accept`, or `lgtm` to accept the build
- Type `quit` or `exit` to cancel

## Policy Enforcement

The `PolicyResolver` runs governance checks after each agent generates code. The governance engine loads 58 rules across 13 policy files (security, Azure, and integration domains) plus 33 anti-pattern checks across 9 domains.

When a violation is detected, the resolver presents three options:

1. **Accept** -- Use the compliant alternative suggested by the policy.
2. **Override** -- Keep the original code and provide a justification (persisted to build state).
3. **Regenerate** -- Send the violation details back to the agent as fix instructions and regenerate the stage.

When `--auto-accept` is passed, the default recommendation is applied automatically without prompting.

All resolutions are persisted to `.prototype/state/build.yaml` in the `policy_overrides` field.

## QA Remediation

The QA remediation loop is the automatic cycle in Phase 4. It ensures generated code meets quality standards before the user sees it. The flow is:

```
QA review  -->  identify affected stages  -->  regenerate with fix instructions
    ^                                                    |
    |                                                    v
    +--- re-review remediated code <---------------------+
```

- The architect agent is used first to map QA findings to stages; regex fallback is used if the agent call fails.
- A maximum of 2 remediation attempts per stage prevents infinite loops.
- Governance severity escalates with each attempt: "MUST fix" to "CRITICAL" to "FINAL ATTEMPT."
- If QA fails after max attempts, the build **stops**. The stage remains in "validating" status and the user is shown only the issue descriptions (not full file contents). The user fixes the files manually and re-runs the build, which re-validates without regenerating.

## Stage Lifecycle

Stages progress through sub-states during the build:

```
pending → generating → validating → generated
              ↑              ↓
              └── (user fixes files, re-runs build)
```

- **pending** -- not yet generated
- **generating** -- AI agent is producing files. If interrupted (timeout, crash), re-entry deletes artifacts and regenerates from scratch.
- **validating** -- files on disk, awaiting QA. If QA fails, build stops. User fixes files manually, re-runs build, QA re-validates existing files.
- **generated** -- QA passed. Terminal success state. Only set after VERDICT: PASS.

When a "validating" stage passes QA on re-run, all downstream "generated" stages are reset to "pending" to regenerate with updated upstream outputs.

## Timeout Resilience

API timeouts trigger exponential backoff retry (up to 5 attempts: 15s, 30s, 60s, 120s waits). Retry status is shown in the TUI. If all retries fail, the stage remains as "generating" and the build stops.

## Generation Directives

The build pipeline injects several CRITICAL directives into every code generation prompt:

- **Directive hierarchy** -- NEVER/MUST directives in policies always override architecture context and POC notes during generation. Users can override post-generation via PolicyResolver.
- **Tag placement** -- Tags on `azapi_resource` must be a top-level attribute, never inside the `body` block. Tags inside body are rejected.
- **Scope boundary** -- Only resources listed in "Services in This Stage" or required by policy companions may be generated. Unrequested subnets, firewall rules, and speculative resources are rejected.
- **Provider restrictions** -- Only `hashicorp/azapi` is allowed. `azurerm` and `random` providers are rejected. All resources must use `azapi_resource` with ARM types.
- **Subnet drift prevention** -- VNet subnets must be created as separate child resources, not inline in the VNet body. Inline subnets cause Terraform state drift.
- **deploy.sh requirements** -- Scripts must include `--dry-run`, `--destroy`, `--help` argument parsing, pre-flight validation, post-deployment verification, and error handling. Scripts under 100 lines are rejected.
- **RBAC principal separation** -- Administrative roles target the deploying user; data-plane roles target the application managed identity.
- **Upstream dependency enforcement** -- Stages may only reference other stages listed as explicit upstream dependencies. Unnecessary terraform_remote_state references are rejected.

## Stage Dependencies

Stages deploy in dependency order. Each group depends on the groups above it:

1. **Managed Identity** -- no dependencies; provides principal_id for RBAC
2. **Monitoring** (Log Analytics, App Insights) -- provides workspace_id for diagnostics
3. **Networking** (VNet, subnets, NSGs, DNS, private endpoints) -- provides subnet_id, DNS zone IDs
4. **Data services** (Key Vault, SQL, Cosmos, Storage, etc.) -- depends on identity, monitoring, networking
5. **Compute infrastructure** (Container Apps Environment, App Service, AKS) -- depends on all above
6. **Integration** (APIM, Event Grid, SignalR) -- depends on services they integrate with
7. **Application code** (`category: app`) -- depends on ALL infrastructure; generates source code, Dockerfiles, deploy scripts
8. **Documentation** (`category: docs`) -- depends on all stages; must be last

## Output Structure

Generated code is organized under the project directory by deployment stage:

```
<project>/
  infra/
    stage-01-networking/
      main.tf (or main.bicep)
      variables.tf
      outputs.tf
      ...
    stage-02-data/
      main.tf
      ...
    stage-03-compute/
      main.tf
      ...
  apps/
    stage-04-api/
      src/
      Dockerfile
      ...
  .prototype/
    state/
      build.yaml          # Build state (stages, policy resolutions, files)
      escalation.yaml     # Escalation tracking (if blockers encountered)
```

Directory names and structure are derived from the deployment plan. The exact layout depends on the architecture and IaC tool.

## Dry-Run Mode

When `--dry-run` is passed, the build session:

- Derives the deployment plan (or loads the existing one)
- Shows the stages that would be generated
- Lists the agents that would be invoked for each stage
- Does **not** write any files to disk
- Returns `{"status": "dry-run"}`

This is useful for previewing the build plan before committing to a full generation cycle.

## Examples

### Basic build from a completed design

```bash
az prototype build
```

### Build only infrastructure code

```bash
az prototype build --scope infra
```

### Preview what would be generated

```bash
az prototype build --dry-run
```

### Check build progress

```bash
az prototype build --status
```

### Auto-accept policy defaults (non-interactive policy resolution)

```bash
az prototype build --auto-accept
```

### Start a fresh build (discard previous state)

```bash
az prototype build --reset
```

## Related Pages

- [Stage: Design](Stage-Design) -- produces the architecture consumed by the build stage
- [Stage: Deploy](Stage-Deploy) -- deploys the code generated by the build stage
- [Home](Home)
