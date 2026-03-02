# Generator Reference

The pipeline includes 17 generators, each responsible for producing a specific set of artifacts. Generators are located in `requirements_engineer/generators/`.

## Summary

| Generator | File | LLM? | Stage | Output |
|-----------|------|------|-------|--------|
| User Story | `user_story_generator.py` | Yes | 4 | `user_stories.md`, `epics.md` |
| API Spec | `api_spec_generator.py` | Yes | 5 | `openapi_spec.yaml` |
| Realtime Spec | `realtime_spec_generator.py` | Yes | 5b | `asyncapi_spec.yaml` |
| Data Dictionary | `data_dictionary_generator.py` | Yes | 6 | `data_dictionary.md` |
| Tech Stack | `tech_stack_generator.py` | Yes | 7 | `tech_stack.md` |
| Architecture | `architecture_generator.py` | Yes | 7.5 | `architecture.md` |
| Test Case | `test_case_generator.py` | Yes | 8 | `test_documentation.md` |
| Test Factory | `test_factory_generator.py` | No | 8.6 | `test_factories/` |
| State Machine | `state_machine_generator.py` | Yes | 8.75 | `state_machines.md` |
| UX Design | `ux_design_generator.py` | Yes | 9 | `ux_specification.md` |
| UI Design | `ui_design_generator.py` | Yes | 10 | `ui_design_spec.md` |
| Component Composition | `component_composition_generator.py` | Yes | 10.5 | `component_compositions.md` |
| Diagrams | (in `run_re_system.py`) | Yes | 11 | `diagrams/*.mmd` |
| Work Breakdown | (in `run_re_system.py`) | Yes | 12 | `work_packages.md` |
| Config & Environment | `config_generator.py` | No | 12.5 | `config_env/` |
| Task | `task_generator.py` | Yes | 13 | `task_list.md` |
| Link Config | `link_config_generator.py` | No | 14 | `link_config.json` |

---

## Generator Details

### User Story Generator

**File:** `user_story_generator.py`
**Stage:** 4 — User Stories

Converts requirements into user stories in "As a [persona], I want to [action], so that [benefit]" format. Each story includes acceptance criteria in Given-When-Then format. Stories are grouped into epics based on thematic similarity.

**Config (`generators.user_story`):**
- `model` — LLM model to use
- `temperature` — Generation temperature
- `max_tokens` — Max tokens per call

**Features:**
- Token management for chunking large requirement sets
- Automatic epic grouping
- Acceptance criteria in Given-When-Then format

---

### API Spec Generator

**File:** `api_spec_generator.py`
**Stage:** 5 — API Specification

Derives an OpenAPI 3.0 specification from requirements and user stories.

**Config (`generators.api_spec`):**
- `model`, `temperature`, `max_tokens`
- `include_error_schemas` — Generate ErrorResponse schemas (default: true)
- `include_pagination` — Generate PaginationMeta wrapper (default: true)

**Features:**
- Error response schemas with `ErrorResponse` component
- 201 response bodies for POST endpoints
- Auth override with `is_public` flag per endpoint
- Multipart `content_type` support for file uploads
- PaginationMeta wrapper for list endpoints
- Token-based chunking for large requirement sets

---

### Realtime Spec Generator

**File:** `realtime_spec_generator.py`
**Stage:** 5b — Realtime Specification

Generates AsyncAPI 2.6 specifications for WebSocket and real-time features.

**Config (`generators.realtime_spec`):**
- `enabled` — Enable/disable (default: false)
- `model`, `temperature`, `max_tokens`

**Features:**
- Identifies real-time requirements from full requirement set
- WebSocket channel definitions with publish/subscribe operations
- Message schemas with payload definitions
- Connection parameters and authentication

---

### Data Dictionary Generator

**File:** `data_dictionary_generator.py`
**Stage:** 6 — Data Dictionary

Extracts domain entities, attributes, data types, constraints, and relationships.

**Config (`generators.data_dictionary`):**
- `model`, `temperature`, `max_tokens`
- `enforce_audit_fields` — Add created_at/updated_at to all entities (default: true)
- `enforce_snake_case` — Convert field names to snake_case (default: true)
- `generate_junction_tables` — Generate junction tables for N:M relationships (default: true)

**Features:**
- Junction table generation for many-to-many relationships
- Foreign key column markers
- Enum value definitions
- `max_length` constraints for string fields
- `is_indexed` hints for query-heavy fields
- Audit field enforcement (created_at, updated_at, deleted_at)
- snake_case naming convention enforcement

---

### Tech Stack Generator

**File:** `tech_stack_generator.py`
**Stage:** 7 — Tech Stack

Generates technology recommendations based on project requirements.

**Config (`generators.tech_stack`):**
- `model`, `temperature`, `max_tokens`
- `pin_versions` — Include pinned version numbers (default: true)

**Features:**
- Frontend, backend, database, infrastructure, and integration categories
- Pinned version numbers and package names
- Justification for each technology choice

---

### Architecture Generator

**File:** `architecture_generator.py`
**Stage:** 7.5 — Architecture

Produces C4 diagrams and deployment architecture based on requirements, tech stack, and entity/API counts.

**Config (`generators.architecture`):**
- `enabled` — Enable/disable (default: true)
- `max_services` — Maximum number of services to decompose into

**Features:**
- C4 Context and Container diagrams (Mermaid)
- Service decomposition
- Deployment diagrams
- Data flow diagrams
- Automatic complexity assessment from API/entity counts

---

### Test Case Generator

**File:** `test_case_generator.py`
**Stage:** 8 — Test Cases

Generates Gherkin/BDD feature files with scenarios from user stories.

**Config (`generators.test_case`):**
- `model`, `temperature`, `max_tokens`

**Features:**
- Gherkin feature files with Given-When-Then scenarios
- Test coverage matrix (story → test mapping)
- `test_framework` recommendation (pytest-bdd, Cucumber, etc.)
- `mock_strategy` recommendation per test
- Token-based chunking for large story sets

---

### Test Factory Generator

**File:** `test_factory_generator.py`
**Stage:** 8.6 — Test Factories

Generates test data factories from the data dictionary. Fully programmatic — no LLM calls.

**Config (`generators.test_factory`):**
- `enabled` — Enable/disable (default: true)

**Features:**
- Language-aware output: Python (factory_boy), TypeScript (@faker-js/faker), Go (gofakeit), Java (Javafaker)
- Seed data generation
- Factory summary documentation
- Maps data dictionary types to faker methods

---

### State Machine Generator

**File:** `state_machine_generator.py`
**Stage:** 8.75 — State Machines

Extracts state machines from requirements and user stories.

**Config (`generators.state_machine`):**
- `enabled` — Enable/disable (default: true)

**Features:**
- State identification with entry/exit actions
- Transition definitions with guards and actions
- Mermaid `stateDiagram-v2` visualizations
- Lifecycle analysis from user stories

---

### UX Design Generator

**File:** `ux_design_generator.py`
**Stage:** 9 — UX Design

Generates user experience design artifacts.

**Config (`generators.ux_design`):**
- `model`, `temperature`, `max_tokens`
- `max_flows` — Maximum number of user flows
- `rotate_personas` — Enable persona diversity rotation

**Features:**
- Persona definitions with demographics and goals
- User flow diagrams
- Information architecture
- Accessibility requirements (WCAG)
- Validation rules via dedicated prompt

---

### UI Design Generator

**File:** `ui_design_generator.py`
**Stage:** 10 — UI Design

Generates UI design specifications.

**Config (`generators.ui_design`):**
- `screen_model`, `temperature`, `max_tokens`
- `max_screens` — Maximum number of screens to generate
- `diversify_screens` — Enable category round-robin for screen diversity
- `include_navigation` — Include navigation map

**Features:**
- Design system tokens (colors, typography, spacing)
- Component library definitions
- Screen specifications with ASCII wireframes
- State bindings per screen
- Navigation map
- Responsive layout guidelines
- Category round-robin for diverse screen coverage

---

### Component Composition Generator

**File:** `component_composition_generator.py`
**Stage:** 10.5 — Component Compositions

Maps UI components to screens and generates per-screen compositions.

**Config (`generators.component_composition`):**
- `enabled` — Enable/disable (default: true)

**Features:**
- Component placement (position, size, responsive behavior)
- Props and data source mapping
- State shape definition per screen
- References UX navigation map for page transitions

---

### Config & Environment Generator

**File:** `config_generator.py`
**Stage:** 12.5 — Config & Environment

Generates deployment configuration templates. Fully programmatic — no LLM calls.

**Config (`generators.config_env`):**
- `enabled` — Enable/disable (default: true)

**Features:**
- `.env.example` with all required variables
- `docker-compose.yml` with service definitions
- Dockerfile template (language-aware)
- Kubernetes manifests (Deployment, Service, ConfigMap)
- GitHub Actions CI/CD pipeline
- Language support: Python, Node.js/TypeScript, Go, Java, Rust, C#

---

### Task Generator

**File:** `task_generator.py`
**Stage:** 13 — Task List

Generates actionable tasks from work packages and features.

**Config (`generators.task`):**
- `model`, `temperature`, `max_tokens`

**Features:**
- Task derivation from work packages
- Effort estimation (hours/story points)
- Dependency tracking between tasks
- Assignment recommendations
- Priority ordering

---

### Link Config Generator

**File:** `link_config_generator.py`
**Stage:** 14 — Link Configuration

Generates `link_config.json` for dashboard visualization. Programmatic — no LLM calls.

**Features:**
- Discovers 8+ link types from artifact relationships
- Req → Story, Story → Test, Req → API, API → Screen, Entity → API, Screen → Entity, Test → API, and metadata links
- Used by the dashboard auto-linker for graph visualization

---

## Common Patterns

All LLM-based generators share these patterns:

1. **Token management** — Large input sets are chunked to stay within model context windows; results are aggregated
2. **JSON parsing** — 4-strategy parsing: direct → markdown-fence → generic-fence → bracket-match
3. **Cost tracking** — Every LLM call records token usage and cost via `LLMLogger`
4. **Training data capture** — Prompts and responses are forwarded to `TrainingDataCollector` for fine-tuning export
5. **Error resilience** — Retry with backoff on API failures; graceful degradation on parse errors
