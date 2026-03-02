# Requirements Engineer

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-green.svg)](https://www.python.org/downloads/)

**AI-powered requirements engineering pipeline** that transforms a project idea into a complete, traceable set of software artifacts — requirements, user stories, API specs, data dictionaries, test cases, UX/UI designs, architecture diagrams, and more.

Built on top of [AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) tree-search patterns, the pipeline uses LLM agents to draft, evaluate, and iteratively refine every artifact until quality gates are met.

## Features

- **21-stage enterprise pipeline** — from raw project input to full specification package
- **17 generators** — user stories, OpenAPI 3.0, AsyncAPI 2.6, data dictionary, Gherkin tests, UX/UI design, architecture (C4), state machines, component compositions, and more
- **Iterative trace refinement** — tree-search (BFTS) aligns requirements → stories → tests across the trace hierarchy
- **Self-critique with auto-fix** — detects orphan requirements, missing acceptance criteria, subjective terms, and auto-repairs them
- **Per-stage quality gates** — configurable thresholds block the pipeline when traceability or completeness drops
- **Live dashboard** — Canvas (graph visualization), Wizard (requirement mining), and Pipeline (stage progress) tabs
- **Wizard with AutoGen agents** — 4 Society-of-Mind teams auto-enrich requirements with stakeholder analysis, context, gap detection, and constraints
- **20+ node types on canvas** — requirements, epics, user stories, tests, APIs, screens, personas, services, state machines, infrastructure, design tokens, and more
- **Auto-linking** — discovers and visualizes cross-artifact relationships (req→story→test, api→screen, entity→api, etc.)
- **Cost tracking** — per-stage and per-model token usage and cost reporting
- **Checkpoint & resume** — restart from any stage without re-running earlier stages
- **Training data export** — captures all LLM calls as JSONL for fine-tuning

## Architecture

```mermaid
flowchart TD
    INPUT["Project Input JSON"] --> S1["1. Config Loading"]
    S1 --> S2["2. Init Journal"]
    S2 --> S3["3. Discovery Pass"]
    S3 --> S4["4. User Stories"]
    S4 --> S5["5. API Spec (OpenAPI)"]
    S5 --> S5b["5b. Realtime Spec (AsyncAPI)"]
    S5b --> S6["6. Data Dictionary"]
    S6 --> S7["7. Tech Stack"]
    S7 --> S7h["7.5 Architecture (C4)"]
    S7h --> S8["8. Test Cases (Gherkin)"]
    S8 --> S8h["8.5 Trace Refinement"]
    S8h --> S8f["8.6 Test Factories"]
    S8f --> S8s["8.75 State Machines"]
    S8s --> S9["9. UX Design"]
    S9 --> S10["10. UI Design"]
    S10 --> S10h["10.5 Component Compositions"]
    S10h --> S11["11. Mermaid Diagrams"]
    S11 --> S12["12. Work Breakdown"]
    S12 --> S12h["12.5 Config & Environment"]
    S12h --> S13["13. Task List"]
    S13 --> S14["14. Reports"]
    S14 --> S15["15. Self-Critique & Auto-Fix"]

    S15 --> OUT["enterprise_output/<project>/"]
    S15 -.-> DASH["Live Dashboard"]

    style INPUT fill:#2d5a27,stroke:#4a4
    style OUT fill:#1a3a5c,stroke:#48f
    style DASH fill:#5c3a1a,stroke:#f84
```

## Quick Start

### Prerequisites

- Python 3.10+
- An [OpenRouter](https://openrouter.ai/) API key (primary LLM provider)

### Installation

```bash
git clone --recurse-submodules https://github.com/Flissel/requirements-engineer.git
cd requirements-engineer
pip install -r requirements.txt
```

### Environment Setup

```bash
cp .env.example .env
# Edit .env and add your API key:
# OPENROUTER_API_KEY=your-key-here
```

### Run the Pipeline

```bash
# Run with a project input file
python run_re_system.py --project re_ideas/sample_project.json --mode enterprise

# Run with the live dashboard
python run_re_system.py --project re_ideas/sample_project.json --dashboard

# Resume a previous run
python run_re_system.py --resume enterprise_output/my-project/ --dashboard

# Launch the dashboard standalone (browse existing outputs)
python start_dashboard.py --resume enterprise_output/my-project/
```

## Pipeline Stages

| # | Stage | Description | Type |
|---|-------|-------------|------|
| 1 | Config Loading | Loads project JSON and configuration | Setup |
| 2 | Init Journal | Initializes requirement journal and metrics | Setup |
| 3 | Discovery | LLM-driven requirement extraction from project input | LLM |
| 4 | User Stories | Converts requirements to user stories and epics | LLM |
| 5 | API Spec | Generates OpenAPI 3.0 specification | LLM |
| 5b | Realtime Spec | Generates AsyncAPI 2.6 for WebSocket channels | LLM |
| 6 | Data Dictionary | Extracts domain entities, relationships, glossary | LLM |
| 7 | Tech Stack | Technology recommendations with pinned versions | LLM |
| 7.5 | Architecture | C4 diagrams, service decomposition, deployment | LLM |
| 8 | Test Cases | Gherkin/BDD scenarios with coverage matrix | LLM |
| 8.5 | Trace Refinement | Tree-search iterative quality improvement | LLM |
| 8.6 | Test Factories | Language-aware test data factories | Programmatic |
| 8.75 | State Machines | State lifecycles with Mermaid stateDiagrams | LLM |
| 9 | UX Design | Personas, user flows, information architecture | LLM |
| 10 | UI Design | Design system tokens, component library, screens | LLM |
| 10.5 | Component Compositions | Maps components to screens with layouts | LLM |
| 11 | Diagrams | Mermaid diagrams (flowchart, sequence, class, ER) | LLM |
| 12 | Work Breakdown | Feature-based work packages with effort estimates | LLM |
| 12.5 | Config & Environment | Dockerfile, docker-compose, K8s, CI/CD templates | Programmatic |
| 13 | Task List | Actionable tasks with dependencies and assignments | LLM |
| 14 | Reports | Traceability matrix and quality reports | Mixed |
| 15 | Self-Critique | Automated quality analysis with auto-fix | LLM |

Stages marked as conditional can be enabled/disabled via `re_config.yaml` or CLI flags. See [Pipeline Stages](docs/pipeline-stages.md) for details.

## Output Structure

```
enterprise_output/<project-name>/
├── requirements.md            # Discovered requirements
├── user_stories.md            # User stories with acceptance criteria
├── epics.md                   # Epic groupings
├── openapi_spec.yaml          # OpenAPI 3.0 specification
├── asyncapi_spec.yaml         # AsyncAPI 2.6 (WebSocket)
├── data_dictionary.md         # Entities, attributes, relationships
├── tech_stack.md              # Technology recommendations
├── architecture.md            # C4 diagrams, service decomposition
├── test_documentation.md      # Gherkin test scenarios
├── test_factories/            # Language-specific test data factories
├── state_machines.md          # State machine definitions
├── ux_specification.md        # Personas, flows, IA
├── ui_design_spec.md          # Design system, components, screens
├── component_compositions.md  # Per-screen component layouts
├── diagrams/                  # Mermaid diagram files (.mmd)
├── work_packages.md           # Work breakdown structure
├── config_env/                # Dockerfile, docker-compose, K8s, CI/CD
├── task_list.md               # Actionable task list
├── quality/                   # Quality reports and traceability matrix
├── training_data/             # LLM call logs (JSONL)
├── pipeline_manifest.json     # Stage I/O manifest with costs
└── link_config.json           # Dashboard cross-link configuration
```

## Configuration

The pipeline is configured through `re_config.yaml` and environment variables. Key sections:

| Section | Purpose |
|---------|---------|
| `generators.*` | Per-generator model, temperature, and feature flags |
| `stages.*` | Max iterations per pipeline stage |
| `validation.*` | Quality thresholds (completeness, consistency, testability) |
| `quality_gates.*` | Minimum counts and ratios per stage |
| `treesearch.*` | Trace refinement thresholds and iteration limits |
| `critique.*` | Self-critique model and settings |
| `wizard.*` | AutoGen agent models and confidence thresholds |
| `cost_tracking.*` | Per-model pricing for cost estimation |

See [Configuration Reference](docs/configuration.md) for the full reference.

## Dashboard

The live dashboard provides three views:

- **Canvas** — Interactive graph visualization with 20+ node types, auto-linking, drag-and-drop, and a detail panel
- **Wizard** — 6-step requirement mining flow with AutoGen agent enrichment and a suggestion queue
- **Pipeline** — Real-time stage progress cards with quality gate badges and cost tracking

```bash
# Launch with pipeline
python run_re_system.py --project input.json --dashboard --dashboard-port 8080

# Launch standalone
python start_dashboard.py --resume enterprise_output/my-project/ --port 8080
```

See [Dashboard Guide](docs/dashboard-guide.md) for usage details.

## arch_team Submodule

The `external/arch_team` directory contains the [req-orchestrator](https://github.com/Flissel/-req-orchestrator) submodule, which provides additional orchestration capabilities. To initialize it:

```bash
git submodule update --init --recursive
```

## Documentation

- [Pipeline Stages](docs/pipeline-stages.md) — Detailed stage descriptions, inputs, outputs, and quality gates
- [Dashboard Guide](docs/dashboard-guide.md) — Canvas, Wizard, and Pipeline tab usage
- [Generator Reference](docs/generator-reference.md) — All 17 generators with config options
- [Configuration Reference](docs/configuration.md) — Environment variables and re_config.yaml reference

## License

This project is licensed under the Apache License 2.0 — see the [LICENSE](LICENSE) file for details.
