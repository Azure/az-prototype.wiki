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
| `--path` | string | None | Output directory for generated documents. Defaults to the project directory. |
| `--json` / `-j` | flag | `false` | Output machine-readable JSON instead of formatted display. |

### Generate Spec Kit

```
az prototype generate speckit [--path PATH]
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `--path` | string | None | Output directory for the spec-kit bundle. Defaults to the project directory. |
| `--json` / `-j` | flag | `false` | Output machine-readable JSON instead of formatted display. |

## Documentation Output

The `generate docs` command produces project documentation covering:

- **Architecture overview** -- high-level description of the designed system, services, and their relationships
- **Service documentation** -- per-service details including configuration, SKUs, and dependencies
- **Deployment guide** -- instructions for deploying the generated infrastructure and application code
- **Configuration reference** -- documentation of project settings, environment variables, and secrets

The exact documents generated depend on the project's design and build state. The doc-agent analyzes the available context and produces documentation appropriate for the prototype.

## Spec Kit Bundle

The `generate speckit` command produces a bundled specification package containing:

- Architecture diagrams and descriptions
- Requirements and scope documentation
- Cost estimates (if available from [cost analysis](Cost-Analysis.md))
- Deployment plan summary
- Service inventory with configurations

The spec kit is intended as a handoff artifact -- a self-contained package that communicates the prototype design to stakeholders or teams who will continue development.

## AI-Populated vs Static Generation

The documentation system operates in two modes:

### AI-Populated (Design Context Available)

When the design stage has been completed, the `doc-agent` has access to:

- Discovery conversation results (requirements, scope decisions)
- Architecture design (services, configurations, dependencies)
- Build state (generated code, deployment plan)
- Cost analysis results (if available)

The agent fills documentation templates with project-specific content, producing tailored documentation that reflects the actual prototype design.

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
