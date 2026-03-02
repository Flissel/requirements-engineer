# Pipeline Stages

The requirements engineering pipeline runs 21 stages sequentially. Each stage produces artifacts that feed into subsequent stages, forming a traceable chain from raw project input to a complete specification package.

## Stage Overview

```mermaid
flowchart LR
    subgraph Setup
        S1[1. Config] --> S2[2. Journal]
    end
    subgraph Core["Core Generation"]
        S3[3. Discovery] --> S4[4. Stories]
        S4 --> S5[5. API]
        S5 --> S5b[5b. Realtime]
        S5b --> S6[6. Data Dict]
        S6 --> S7[7. Tech Stack]
        S7 --> S7h[7.5 Architecture]
    end
    subgraph Testing
        S8[8. Tests] --> S8h[8.5 Trace]
        S8h --> S8f[8.6 Factories]
        S8f --> S8s[8.75 State Machines]
    end
    subgraph Design
        S9[9. UX] --> S10[10. UI]
        S10 --> S10h[10.5 Components]
    end
    subgraph Delivery
        S11[11. Diagrams] --> S12[12. WBS]
        S12 --> S12h[12.5 Config]
        S12h --> S13[13. Tasks]
        S13 --> S14[14. Reports]
        S14 --> S15[15. Critique]
    end
    Setup --> Core --> Testing --> Design --> Delivery
```

## Checkpoints & Resume

Every stage saves its output to disk immediately after completion. The pipeline can be resumed from any point:

```bash
# Resume from existing output (skips completed stages)
python run_re_system.py --resume enterprise_output/my-project/

# Resume with dashboard
python run_re_system.py --resume enterprise_output/my-project/ --dashboard
```

The `pipeline_manifest.json` file tracks which stages have completed, their duration, cost, and I/O artifacts.

## Quality Gates

Quality gates run after key stages and block the pipeline if thresholds are not met:

| Gate | Default Threshold | Metric |
|------|-------------------|--------|
| Discovery | `min_requirements: 3` | Minimum requirement count |
| Analysis | `min_classified: 0.8` | Ratio of classified requirements |
| Specification | `min_acceptance_criteria: 1` | Minimum criteria per story |
| Validation | `min_quality_score: 0.7` | Overall quality score |
| Presentation | `min_pages: 2` | Minimum generated pages |

Thresholds are configured in `re_config.yaml` under `quality_gates.*`.

---

## Stage Details

### Stage 1 — Config Loading

| Property | Value |
|----------|-------|
| **Number** | 1 |
| **Type** | Setup |
| **Input** | Project JSON file, `re_config.yaml`, `.env` |
| **Output** | Merged configuration object |
| **LLM** | No |

Loads the project input JSON, merges it with `re_config.yaml` defaults, and resolves environment variables. Creates the output directory structure.

### Stage 2 — Init Journal

| Property | Value |
|----------|-------|
| **Number** | 2 |
| **Type** | Setup |
| **Input** | Configuration object |
| **Output** | RequirementJournal, SelfCritiqueEngine |
| **LLM** | No |

Initializes the requirement journal (tree-versioned storage for all artifacts), metrics tracking, training data collector, and the self-critique engine.

### Stage 3 — Discovery Pass

| Property | Value |
|----------|-------|
| **Number** | 3 |
| **Type** | LLM |
| **Input** | Project description, constraints, goals |
| **Output** | `requirements.md` |
| **Quality Gate** | `min_requirements: 3` |

Extracts functional and non-functional requirements from the project input. The LLM analyzes the project description, identifies stakeholders, and produces structured requirements with IDs, categories, priorities, and descriptions.

### Stage 4 — User Stories

| Property | Value |
|----------|-------|
| **Number** | 4 |
| **Type** | LLM |
| **Input** | `requirements.md` |
| **Output** | `user_stories.md`, `epics.md` |
| **CLI Flag** | Always enabled |

Converts requirements into user stories in "As a [persona], I want to [action], so that [benefit]" format. Each story includes acceptance criteria in Given-When-Then format. Stories are grouped into epics. Uses token management to chunk large requirement sets.

### Stage 5 — API Specification

| Property | Value |
|----------|-------|
| **Number** | 5 |
| **Type** | LLM (conditional) |
| **Input** | `requirements.md`, `user_stories.md` |
| **Output** | `openapi_spec.yaml` |
| **CLI Flag** | `--with-api-spec` / `--no-api-spec` |
| **Config** | `generators.api_spec.*` |

Generates an OpenAPI 3.0 specification including endpoints, request/response schemas, error schemas, authentication, and pagination. Features include `is_public` auth override and multipart `content_type` support.

### Stage 5b — Realtime Specification

| Property | Value |
|----------|-------|
| **Number** | 5b |
| **Type** | LLM (conditional) |
| **Input** | `requirements.md`, `user_stories.md` |
| **Output** | `asyncapi_spec.yaml` |
| **Config** | `generators.realtime_spec.enabled` |

Generates an AsyncAPI 2.6 specification for WebSocket and real-time features. Identifies real-time requirements and derives channels, events, message schemas, and connection parameters.

### Stage 6 — Data Dictionary

| Property | Value |
|----------|-------|
| **Number** | 6 |
| **Type** | LLM (conditional) |
| **Input** | `requirements.md`, `user_stories.md` |
| **Output** | `data_dictionary.md` |
| **CLI Flag** | `--with-data-dict` / `--no-data-dict` |
| **Config** | `generators.data_dictionary.*` |

Extracts domain entities, attributes, data types, constraints, and relationships. Features include junction table generation for N:M relationships, FK column markers, enum values, max_length, indexing hints, audit field enforcement, and snake_case naming.

### Stage 7 — Tech Stack

| Property | Value |
|----------|-------|
| **Number** | 7 |
| **Type** | LLM |
| **Input** | `requirements.md`, `user_stories.md` |
| **Output** | `tech_stack.md` |
| **Config** | `generators.tech_stack.*` |

Generates technology recommendations for frontend, backend, database, infrastructure, and integrations. Includes pinned version numbers and package names for immediate `package.json`/`requirements.txt` use.

### Stage 7.5 — Architecture

| Property | Value |
|----------|-------|
| **Number** | 7.5 |
| **Type** | LLM (conditional) |
| **Input** | `requirements.md`, `tech_stack.md`, API/entity counts |
| **Output** | `architecture.md` |
| **Config** | `generators.architecture.enabled` |

Produces C4 Context and Container diagrams, deployment diagrams, service decomposition, and data flow diagrams in Mermaid format. Analyzes requirements and tech stack to determine appropriate architecture patterns.

### Stage 8 — Test Cases

| Property | Value |
|----------|-------|
| **Number** | 8 |
| **Type** | LLM (conditional) |
| **Input** | `user_stories.md`, `requirements.md` |
| **Output** | `test_documentation.md` |
| **CLI Flag** | `--with-gherkin` / `--no-gherkin` |
| **Config** | `generators.test_case.*` |

Generates Gherkin/BDD feature files with scenarios, test case documentation, and a test coverage matrix. Each user story produces at least one test scenario with Given-When-Then steps. Includes `test_framework` and `mock_strategy` recommendations.

### Stage 8.5 — Trace Refinement

| Property | Value |
|----------|-------|
| **Number** | 8.5 |
| **Type** | LLM (conditional) |
| **Input** | `requirements.md`, `user_stories.md`, `test_documentation.md` |
| **Output** | `quality/trace_refinement_report.md` |
| **Config** | `treesearch.*` |

Uses tree-search (BFTS) patterns to iteratively refine the trace hierarchy. The `TraceWalker` performs DFS across epic → requirement → user story → test case, evaluating each node against its parent for coverage, clarity, feasibility, and testability. Nodes below threshold are refined or debugged.

### Stage 8.6 — Test Factories

| Property | Value |
|----------|-------|
| **Number** | 8.6 |
| **Type** | Programmatic (conditional) |
| **Input** | `data_dictionary.md`, `tech_stack.md` |
| **Output** | `test_factories/` directory |
| **Config** | `generators.test_factory.enabled` |

Generates language-appropriate test data factories based on the tech stack. Supports Python (factory_boy), TypeScript (@faker-js/faker), Go (gofakeit), and Java (Javafaker). Includes seed data and factory summary documentation. Fully programmatic — no LLM calls needed.

### Stage 8.75 — State Machines

| Property | Value |
|----------|-------|
| **Number** | 8.75 |
| **Type** | LLM (conditional) |
| **Input** | `requirements.md`, `user_stories.md` |
| **Output** | `state_machines.md` |
| **Config** | `generators.state_machine.enabled` |

Identifies entities with meaningful state lifecycles and generates state machines with states, transitions, guards, actions, and Mermaid `stateDiagram-v2` visualizations.

### Stage 9 — UX Design

| Property | Value |
|----------|-------|
| **Number** | 9 |
| **Type** | LLM |
| **Input** | `requirements.md`, `user_stories.md` |
| **Output** | `ux_specification.md` |
| **Config** | `generators.ux_design.*` |

Generates UX artifacts including personas (with rotating diversity), user flows, information architecture, accessibility requirements, and validation rules.

### Stage 10 — UI Design

| Property | Value |
|----------|-------|
| **Number** | 10 |
| **Type** | LLM |
| **Input** | `user_stories.md`, `requirements.md`, `ux_specification.md` |
| **Output** | `ui_design_spec.md` |
| **Config** | `generators.ui_design.*` |

Generates design system tokens, component library, screen specifications (with ASCII wireframes), state bindings, navigation map, and responsive layout guidelines. Uses category round-robin for screen diversity.

### Stage 10.5 — Component Compositions

| Property | Value |
|----------|-------|
| **Number** | 10.5 |
| **Type** | LLM (conditional) |
| **Input** | `ui_design_spec.md`, `ux_specification.md` |
| **Output** | `component_compositions.md` |
| **Config** | `generators.component_composition.enabled` |

Maps UI components to screens and generates per-screen compositions showing component positions, props, responsive behavior, data sources, and state shape.

### Stage 11 — Mermaid Diagrams

| Property | Value |
|----------|-------|
| **Number** | 11 |
| **Type** | LLM |
| **Input** | All prior artifacts |
| **Output** | `diagrams/` directory (.mmd files) |
| **Config** | `diagrams.*` |

Generates Mermaid diagrams: flowcharts, sequence diagrams, class diagrams, ER diagrams, state diagrams, and C4 Context diagrams. Smart selection determines which diagram types are relevant. Optional Kilo Agent integration for enhanced generation.

### Stage 12 — Work Breakdown

| Property | Value |
|----------|-------|
| **Number** | 12 |
| **Type** | LLM |
| **Input** | `requirements.md`, `user_stories.md`, `epics.md` |
| **Output** | `work_packages.md` |

Generates a feature-based work breakdown structure with effort estimates, dependencies, and milestone assignments.

### Stage 12.5 — Config & Environment

| Property | Value |
|----------|-------|
| **Number** | 12.5 |
| **Type** | Programmatic (conditional) |
| **Input** | `tech_stack.md`, `architecture.md` |
| **Output** | `config_env/` directory |
| **Config** | `generators.config_env.enabled` |

Generates deployment configuration templates: `.env.example`, `docker-compose.yml`, Dockerfile, Kubernetes manifests, and GitHub Actions CI/CD pipeline. Language-aware (Python, Node.js, Go, Java, Rust, C#).

### Stage 13 — Task List

| Property | Value |
|----------|-------|
| **Number** | 13 |
| **Type** | LLM (conditional) |
| **Input** | `work_packages.md`, `user_stories.md` |
| **Output** | `task_list.md` |
| **Config** | `generators.task.*` |

Derives actionable tasks from work packages with effort estimation, dependencies, assignment recommendations, and priority ordering.

### Stage 14 — Reports

| Property | Value |
|----------|-------|
| **Number** | 14 |
| **Type** | Mixed |
| **Input** | All prior artifacts |
| **Output** | `quality/` directory |

Generates the traceability matrix (requirement → story → test → API → screen → entity), quality score reports, and cost summary. The matrix includes columns for API endpoints, screens, and data entities.

### Stage 15 — Self-Critique & Auto-Fix

| Property | Value |
|----------|-------|
| **Number** | 15 |
| **Type** | LLM |
| **Input** | All prior artifacts |
| **Output** | Updated artifacts + `quality/critique_report.md` |
| **Config** | `critique.*` |

Runs automated quality analysis across all artifacts. Detects issues (orphan requirements, missing acceptance criteria, stories without tests, subjective terms) and classifies them as programmatic, LLM-assisted, or manual. Auto-fix repairs programmatic and LLM-assisted issues, then recalculates quality gates.
