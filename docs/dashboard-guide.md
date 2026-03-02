# Dashboard Guide

The live dashboard provides a browser-based interface for visualizing, exploring, and interacting with pipeline artifacts. It runs as an aiohttp web server with WebSocket support for real-time updates.

## Starting the Dashboard

```bash
# Launch with pipeline (auto-opens browser)
python run_re_system.py --project input.json --dashboard --dashboard-port 8080

# Launch standalone (browse existing outputs)
python start_dashboard.py --resume enterprise_output/my-project/ --port 8080

# Launch without auto-opening browser
python start_dashboard.py --resume enterprise_output/my-project/ --no-browser
```

## Tabs

The dashboard has three tabs, accessible from the header bar:

### Canvas Tab

An interactive graph visualization of all project artifacts and their relationships.

**Node Types (20+):**

| Node Type | Icon | Source |
|-----------|------|--------|
| requirement | REQ | `requirements.md` |
| epic | EPIC | `epics.md` |
| user-story | US | `user_stories.md` |
| test | TEST | `test_documentation.md` |
| diagram | DGM | `diagrams/` |
| screen | SCR | `ui_design_spec.md` |
| api-package | API | `openapi_spec.yaml` (grouped by resource) |
| persona | PER | `ux_specification.md` |
| component | CMP | `ui_design_spec.md` |
| task-group | TASK | `task_list.md` (grouped by feature) |
| service | SVC | `architecture.md` |
| state-machine | SM | `state_machines.md` |
| infrastructure | INFRA | `architecture.md` |
| design-tokens | DT | `ui_design_spec.md` |
| entity | ENT | `data_dictionary.md` |

**Auto-Linking:**

The canvas automatically discovers and draws connections between nodes:

- Requirement → User Story (ID-based)
- User Story → Test Case (traceability)
- Requirement → API Endpoint (resource matching)
- API Endpoint → Screen (path-based)
- Entity → API Endpoint (path matching)
- Screen → Entity (data binding)
- Test → API Endpoint (endpoint references)
- Metadata-based links from `link_config.json`

**Interactions:**

- **Click** a node to select it and open the detail panel
- **Drag** nodes to rearrange the layout
- **Sidebar** lists all nodes grouped by type (auto-hides empty sections)
- **Detail panel** shows full data for the selected node (attributes, scores, lists)

### Wizard Tab

A 6-step guided flow for mining and refining requirements from natural language input.

**Steps:**

1. **Input** — Paste or type your project description
2. **Extract** — LLM extracts raw requirements from the text
3. **Validate** — Batch validation of extracted requirements (quality, clarity, feasibility)
4. **Decide** — Accept, reject, improve, split, or request clarification for each requirement
5. **Refine** — Iteratively improve requirements based on feedback
6. **Export** — Generate structured JSON and push to the canvas

**AutoGen Agent Enrichment:**

At steps 1, 3, and 5, the wizard triggers 4 Society-of-Mind agent teams:

| Team | Purpose |
|------|---------|
| Stakeholder Team | Identifies missing stakeholders and their requirements |
| Context Enricher | Adds domain context, constraints, and assumptions |
| Requirement Gap Team | Detects gaps and missing requirements |
| Constraint Team | Identifies technical, business, and regulatory constraints |

Suggestions arrive in a notification queue with confidence scores:
- **≥ 0.85**: Auto-applied (configurable)
- **0.50 – 0.84**: Shown as pending suggestions for user approval
- **< 0.50**: Discarded

**Suggestion Actions:**

- **Approve** — Apply the suggestion to the current wizard state
- **Reject** — Dismiss the suggestion
- **Detail** — View full reasoning before deciding

### Pipeline Tab

Real-time progress tracking for pipeline stages.

**Features:**

- **Stage cards** — Expandable cards for each stage showing status, duration, and description
- **Status indicators** — Running (spinner), Completed (green check), Failed (red X), Skipped (grey)
- **I/O sections** — Each card lists input and output artifacts
- **Quality gate badges** — Pass/fail badges with threshold values
- **Cost tracking** — Per-stage token usage and estimated cost
- **Progress counter** — `[N/21]` stages completed

## REST API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/state` | Current application state |
| GET | `/api/projects` | List available projects |
| GET | `/api/projects/{id}` | Load project data (all artifacts) |
| GET | `/api/pipeline/manifest` | Pipeline manifest with stage status |
| GET | `/api/pipeline/status` | Current pipeline execution status |
| POST | `/api/pipeline/run` | Start pipeline for a project |
| POST | `/api/pipeline/batch` | Run pipeline for multiple projects |
| POST | `/api/pipeline/stop` | Stop running pipeline |
| GET | `/api/history` | Request history |
| GET | `/api/config/validate` | Validate configuration |

**Wizard Endpoints:**

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/wizard/extract` | Extract requirements from text |
| POST | `/api/wizard/generate-json` | Generate JSON from requirements |
| POST | `/api/wizard/validate-batch` | Batch validate requirements |
| POST | `/api/wizard/decide` | Accept/reject/improve requirement |
| POST | `/api/wizard/improve` | Improve a single requirement |
| POST | `/api/wizard/clarify` | Request clarification |
| POST | `/api/wizard/split` | Split a requirement |
| POST | `/api/wizard/answer-clarification` | Answer a clarification |
| POST | `/api/wizard/auto-enrich` | Trigger AutoGen enrichment |
| GET | `/api/wizard/suggestions` | Get pending suggestions |
| POST | `/api/wizard/suggestions/{id}/approve` | Approve suggestion |
| POST | `/api/wizard/suggestions/{id}/reject` | Reject suggestion |

**Link Discovery Endpoints:**

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/links/orphans` | Find orphaned requirements |
| POST | `/api/links/discover` | Auto-discover cross-links |
| GET | `/api/links/pending` | Pending link suggestions |
| POST | `/api/links/approve/{id}` | Approve a link |
| POST | `/api/links/reject/{id}` | Reject a link |

## WebSocket Events

Connect to `/ws` for real-time updates. Events are JSON objects with a `type` field:

| Event Type | Direction | Description |
|------------|-----------|-------------|
| `stage_started` | Server → Client | A pipeline stage has begun |
| `stage_completed` | Server → Client | A pipeline stage finished |
| `stage_failed` | Server → Client | A pipeline stage errored |
| `stage_skipped` | Server → Client | A pipeline stage was skipped |
| `pipeline_complete` | Server → Client | Full pipeline finished |
| `node_created` | Server → Client | A new node was added to the graph |
| `link_created` | Server → Client | A new link was discovered |
| `wizard_stakeholder_result` | Server → Client | Stakeholder team completed |
| `wizard_context_result` | Server → Client | Context enricher completed |
| `wizard_gap_result` | Server → Client | Gap team completed |
| `wizard_constraint_result` | Server → Client | Constraint team completed |
| `wizard_suggestion_approved` | Server → Client | A suggestion was approved |
| `wizard_suggestion_rejected` | Server → Client | A suggestion was rejected |
