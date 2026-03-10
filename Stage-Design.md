# Stage: Design

## Overview

The design stage is a two-part process that transforms project requirements into a complete Azure architecture:

1. **Discovery conversation** -- An interactive, multi-turn session where the biz-analyst and cloud-architect agents jointly analyze requirements, ask clarifying questions, and build a shared understanding of what needs to be built.
2. **Architecture generation** -- The cloud-architect agent produces a structured architecture document covering services, data flow, security, deployment stages, and application components.

The design stage is **re-entrant**: it can be run multiple times to add context, refine requirements, or regenerate the architecture with new feedback. Discovery state is persisted incrementally, so interrupted sessions resume where they left off.

## Command

```
az prototype design [options]
```

### Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `--artifacts` | No | -- | Path to a directory containing requirement documents, diagrams, or other artifacts to ingest. |
| `--context` | No | -- | Additional context or requirements as free text. |
| `--reset` | No | `false` | Reset design state and start fresh, discarding previous discovery and architecture. |
| `--interactive` / `-i` | No | `false` | Enter an interactive refinement loop after architecture generation. |
| `--status` / `-s` | No | `false` | Show current discovery status (open items, confirmed items) without starting a session. |
| `--skip-discovery` | No | `false` | Skip the discovery conversation and generate architecture directly from existing discovery state. |

### Prerequisites

The project must be initialized (`prototype.yaml` must exist). Run `az prototype init` first if it does not.

## Discovery Conversation

### How It Works

The discovery conversation is a **joint analyst-architect session**. The biz-analyst agent leads the conversation, while the cloud-architect agent's constraints and perspective are injected as system-level context. This means a single AI call per turn incorporates both business analysis and architectural thinking.

The Python code is deliberately minimal -- it manages message history, shuttles text between the user and the AI, and detects session-ending signals. All intelligence (asking the right questions, detecting conflicts, driving convergence) is delegated to the LLM via the agent system prompts.

### Conversation Flow

1. **Seed context**: If `--context` or `--artifacts` are provided, they are passed to the agent as initial material. The agent analyzes what was given and asks targeted follow-up questions rather than proceeding directly.
2. **Multi-turn dialogue**: The user and agent exchange messages in a natural conversation. The agent asks about business goals, user personas, data requirements, security needs, scale expectations, and integration points.
3. **Incremental persistence**: After each exchange, learnings are extracted and saved to `.prototype/state/discovery.yaml`. If the session is interrupted, it resumes with full context on the next run.
4. **Convergence**: The agent tracks open items and confirmed decisions. When it determines that requirements are sufficiently clear, it emits a `[READY]` marker (stripped before display) and produces a requirements summary.

### Session Controls

During the discovery conversation, the following inputs are recognized:

| Input | Effect |
|-------|--------|
| `done`, `end`, `finish`, `accept`, `lgtm`, `continue` | End discovery and proceed to architecture generation |
| `q`, `quit`, `exit` | Cancel the session |
| `/status` | Show current discovery status (open items, confirmed items) |
| `/summary` | Display a summary of what has been gathered so far |
| `/confirmed` | List confirmed decisions |
| `/help` | Show available commands |
| `/open` | Show open items needing resolution |
| `/restart` | Reset discovery and start over |

### Discovery State

State is persisted to `.prototype/state/discovery.yaml` with the following structure:

```yaml
project:
  summary: ""
  goals: []
requirements:
  functional: []
  non_functional: []
constraints: []
decisions: []
open_items: []
confirmed_items: []
risks: []
scope:
  in_scope: []
  out_of_scope: []
  deferred: []
architecture:
  services: []
  integrations: []
  data_flow: ""
conversation_history: []
_metadata:
  created: "2026-03-10T12:00:00+00:00"
  last_updated: "2026-03-10T12:15:00+00:00"
  exchange_count: 8
```

This state is loaded on subsequent runs, allowing the conversation to pick up where it left off.

## Architecture Generation

After discovery completes (or is skipped), the cloud-architect agent generates the architecture document. This process is section-based:

1. **Planning**: The architect analyzes the requirements and produces a section plan (a JSON array of sections to generate).
2. **Section-by-section generation**: Each section is generated individually, allowing progress tracking and parallel task display. Default sections include:
   - Solution Overview
   - Azure Services
   - Architecture Diagram (Mermaid)
   - Data Flow
   - Security
   - Service Configuration
   - Application Components
   - Deployment Stages
   - Future Considerations
3. **IaC feasibility review**: The appropriate IaC agent (terraform or bicep, based on project config) reviews the architecture and validates infrastructure feasibility.

The architect may add, remove, or reorder sections based on the specific requirements gathered during discovery.

### Architecture Output

The generated architecture is:

- **Written to** `concept/docs/ARCHITECTURE.md` -- a full Markdown document with all sections.
- **Stored in** `.prototype/state/design.json` -- the design state file containing the architecture content, iteration count, artifact references, and design decisions.
- **Persisted as discovery learnings** for consumption by the [Build](Stage-Build) stage.

## Artifacts Support

The `--artifacts` flag accepts a path to a directory containing requirement documents. The design stage reads and processes these files before starting the discovery conversation. Supported formats:

| Format | Handling |
|--------|----------|
| Plain text (`.txt`, `.md`, `.csv`, etc.) | Read directly as text content |
| Word documents (`.docx`) | Extracted text and embedded images |
| PowerPoint presentations (`.pptx`) | Extracted text and embedded images |
| PDF files (`.pdf`) | Extracted text content |
| Images (`.png`, `.jpg`, `.gif`, etc.) | Passed to the AI via vision (multimodal content) |

Embedded images from DOCX and PPTX files are automatically extracted and included as vision content, enabling the AI to analyze diagrams, wireframes, and screenshots within documents.

## Re-entrancy

The design stage supports several re-entry patterns:

### Resume a previous session

Simply run `az prototype design` again. The existing discovery state is loaded and the conversation continues from where it left off.

### Add new context

```bash
az prototype design --context "We also need SSO with Azure AD B2C"
```

The new context is fed into the discovery conversation as additional material. The agent integrates it with existing learnings.

### Provide additional artifacts

```bash
az prototype design --artifacts ./updated-specs/
```

New documents are ingested and analyzed alongside existing discovery state.

### Reset and start fresh

```bash
az prototype design --reset
```

Clears all discovery and design state, starting from a blank slate.

### Skip discovery for regeneration

```bash
az prototype design --skip-discovery
```

Uses existing discovery state to regenerate the architecture without re-running the conversation. Useful after modifying discovery state manually or when you want a fresh architecture pass with the same requirements.

### Interactive refinement

```bash
az prototype design -i
```

After architecture generation, enters a refinement loop where you can review `concept/docs/ARCHITECTURE.md` and provide feedback. The architect regenerates the architecture incorporating your changes. Each refinement increments the iteration count. Type `accept`, `done`, or press Enter to finalize.

## Design Output

After a successful design run, the following files are created or updated:

| File | Purpose |
|------|---------|
| `concept/docs/ARCHITECTURE.md` | Full architecture document |
| `.prototype/state/design.json` | Design state (architecture, iterations, artifacts, decisions) |
| `.prototype/state/discovery.yaml` | Discovery learnings (requirements, scope, decisions, conversation history) |
| `prototype.yaml` | Updated with `stages.design.completed`, timestamp, and iteration count |

## Examples

**Start a fresh discovery conversation:**

```bash
az prototype design
```

**Provide upfront context to guide discovery:**

```bash
az prototype design --context "Build a customer portal with Azure AD B2C auth, Cosmos DB backend, and a React SPA hosted on Static Web Apps"
```

**Ingest requirement documents:**

```bash
az prototype design --artifacts ./requirements/
```

**Combine artifacts and context:**

```bash
az prototype design --artifacts ./specs/ --context "Focus on the real-time dashboard component described in the PRD"
```

**Check current discovery status without starting a session:**

```bash
az prototype design -s
```

**Regenerate architecture from existing discovery:**

```bash
az prototype design --skip-discovery
```

**Generate architecture with interactive refinement:**

```bash
az prototype design -i
```

**Reset everything and start over:**

```bash
az prototype design --reset
```

## What Happens Next

Once the architecture is finalized, proceed to the build stage to generate IaC modules and application code:

```bash
az prototype build
```

You can also estimate costs before building:

```bash
az prototype analyze costs
```

Or return to design at any time to refine:

```bash
az prototype design --context "Add a CDN in front of the static site"
```

See [Stage: Build](Stage-Build) for details on code generation.
