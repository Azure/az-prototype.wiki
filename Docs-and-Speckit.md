# Docs and Spec Kit Generation

## Overview

The documentation and spec kit generation commands produce project documentation and bundled specification packages from the design and build context. When design context is available, the `doc-agent` uses AI to populate templates with project-specific content. When no design context exists, static template fallbacks are used.

## Commands

### Generate Docs

```
az prototype generate docs [--path PATH]
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `--path` | string | `concept/docs/` | Output directory for generated documents. |
| `--json` / `-j` | flag | `false` | Output machine-readable JSON instead of formatted display. |

### Generate Spec Kit

```
az prototype generate speckit [--path PATH]
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `--path` | string | `concept/.specify/` | Output directory for the spec-kit bundle. |
| `--json` / `-j` | flag | `false` | Output machine-readable JSON instead of formatted display. |

## Documentation Output

The `generate docs` command produces project documentation covering:

- **Architecture overview** -- high-level description of the designed system, services, and their relationships
- **Service documentation** -- per-service details including configuration, SKUs, and dependencies
- **Deployment guide** -- instructions for deploying the generated infrastructure and application code
- **Configuration reference** -- documentation of project settings, environment variables, and secrets

The exact documents generated depend on the project's design and build state. The doc-agent analyzes the available context and produces documentation appropriate for the prototype.

## Spec Kit Bundle

The `generate speckit` command produces a bundled specification package in the [spec-kit](https://github.com/github/spec-kit) format. The output directory (default `concept/.specify/`) contains:

| File | Purpose |
|------|---------|
| `constitution.md` | Non-negotiable project principles (Azure-first, IaC, security, cost) |
| `spec.md` | Feature specification with user scenarios, requirements, and scope |
| `plan.md` | Implementation plan with deployment stages, technical context, and cost estimate |
| `tasks.md` | Task breakdown mapped 1:1 to build/deploy stages with status markers (`[x]`/`[!]`/`[ ]`) |
| `production.md` | POC-to-production guidance: SKU upgrades, networking, CI/CD, monitoring, DR, costs |
| `manifest.json` | Bundle metadata (project name, generation date, file list) |

The spec kit is intended as a handoff artifact -- a self-contained package that communicates the prototype design to stakeholders or teams who will continue development.

## AI-Populated vs Static Generation

The documentation system operates in two modes:

### AI-Populated (Design Context Available)

When the design stage has been completed, the `doc-agent` has access to:

- Discovery conversation results (requirements, scope decisions)
- Architecture design (services, configurations, dependencies)
- Build state (generated code, deployment stages with services, SKUs, and status)
- Deploy state (per-stage deploy status: deployed, failed, pending, rolled back)
- Cost analysis results (if available)
- Stage completion flags (init, design, build, deploy)

For spec-kit generation, each template receives a tailored prompt that tells the doc-agent exactly which context sections to use, ensuring tasks map 1:1 to build stages with correct status markers and production readiness guidance uses actual POC SKUs.

### Static Fallback (No Design Context)

When no design context is available (for example, if only `az prototype init` has been run), the system produces template-based documentation with placeholder content. This provides a starting structure that can be filled in manually.

## Doc-Agent

The `doc-agent` built-in agent handles documentation generation. It:

- Does not include standards injection (`_include_standards = False`) to keep the prompt focused on documentation tasks
- Analyzes all available project context (design, build, deploy state)
- Produces structured markdown documents

## Examples

Generate project documentation in the default location:

```bash
az prototype generate docs
```

Generate documentation to a specific directory:

```bash
az prototype generate docs --path ./docs
```

Generate a spec kit bundle:

```bash
az prototype generate speckit
```

Generate a spec kit to a custom path:

```bash
az prototype generate speckit --path ./deliverables/speckit
```

## Related

- [Cost Analysis](Cost-Analysis.md) -- cost estimates included in spec kits
- [Backlog Generation](Backlog-Generation.md) -- development backlog complements documentation
