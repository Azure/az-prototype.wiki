# Cost Analysis

## Overview

The cost analysis command provides AI-driven cost estimation for the architecture designed during the [design stage](Home.md). The cost-analyst agent examines the services, SKUs, and deployment plan, then produces estimated monthly costs across three pricing tiers.

## Command

```
az prototype analyze costs [options]
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `--output-format` | `table`, `json`, or `markdown` | `markdown` | Output format for the cost report. |
| `--refresh` | flag | `false` | Force fresh analysis, bypassing cached results. |
| `--json` / `-j` | flag | `false` | Output machine-readable JSON instead of formatted display. |

## S/M/L Cost Tiers

The cost-analyst agent produces estimates across three tiers to help teams understand the cost spectrum:

| Tier | Description |
|------|-------------|
| **Small (S)** | Minimal SKUs, lowest redundancy, suitable for development and early prototyping. |
| **Medium (M)** | Balanced SKUs with moderate redundancy, suitable for staging and shared environments. |
| **Large (L)** | Production-grade SKUs with full redundancy and scaling, suitable for production workloads. |

Each tier includes per-service cost breakdowns and a total estimated monthly cost. The agent considers the specific Azure services, regions, and configurations from the architecture design.

## Output Formats

### Table

A tabular view with columns for service name, SKU, and estimated monthly cost per tier. Best for quick scanning in the terminal.

### JSON

Machine-readable output suitable for piping into other tools or scripts. Includes structured data for each service and tier.

### Markdown

Formatted markdown with sections for each tier, per-service breakdowns, and summary totals. The default format; suitable for inclusion in documentation or reports.

## Caching

Cost analysis results are cached in the project state. Subsequent runs of `az prototype analyze costs` return the cached report without re-invoking the AI agent. Use `--refresh` to force a fresh analysis -- for example, after modifying the architecture in a design re-run.

## Cost-Analyst Agent

The `cost-analyst` built-in agent is responsible for cost estimation. It:

- Reads the architecture design, service list, and deployment plan
- Maps each service to Azure pricing based on the selected SKUs
- Produces per-service and aggregate estimates across S/M/L tiers
- Does not include standards injection (`_include_standards = False`) to keep the prompt focused on pricing data

The agent operates on the design output; the design stage must be completed before cost analysis can run.

## Examples

Generate a cost report in the default markdown format:

```bash
az prototype analyze costs
```

Output as a table for quick review:

```bash
az prototype analyze costs --output-format table
```

Force a fresh analysis after design changes:

```bash
az prototype analyze costs --refresh
```

Get machine-readable JSON output:

```bash
az prototype analyze costs --output-format json
```
