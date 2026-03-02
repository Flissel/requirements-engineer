# Configuration Reference

The pipeline is configured through two sources: environment variables (`.env`) and a YAML configuration file (`re_config.yaml`).

## Environment Variables

Copy `.env.example` to `.env` and fill in the required values.

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENROUTER_API_KEY` | **Yes** | OpenRouter API key — primary LLM provider |
| `OPENROUTER_BASE_URL` | No | Override base URL (default: `https://openrouter.ai/api/v1`) |
| `OPENROUTER_MODEL` | No | Default model for validation/auto-linker |
| `OPENAI_API_KEY` | No | OpenAI API key (alternative provider) |
| `OPENAI_BASE_URL` | No | OpenAI base URL override |
| `ANTHROPIC_API_KEY` | No | Anthropic API key (alternative provider) |
| `DEEPSEEK_API_KEY` | No | DeepSeek API key |
| `HUGGINGFACE_API_KEY` | No | HuggingFace API key |
| `GEMINI_API_KEY` | No | Google Gemini API key |
| `S2_API_KEY` | No | Semantic Scholar API key |
| `SUPERMEMORY_API_KEY` | No | Supermemory API key (user story deduplication) |
| `USER_STORY_DEDUP_ENABLED` | No | Enable dedup (default: `true`) |
| `USER_STORY_SIMILARITY_THRESHOLD` | No | Similarity threshold 0–1 (default: `0.85`) |

## CLI Arguments

### run_re_system.py

```
python run_re_system.py [OPTIONS]
```

**General:**

| Flag | Default | Description |
|------|---------|-------------|
| `--project, -p` | — | Path to project input JSON file |
| `--config, -c` | auto | Path to configuration YAML |
| `--mode, -m` | `enterprise` | Pipeline mode: `standard` or `enterprise` |
| `--breakdown, -b` | `feature` | Breakdown strategy: `feature`, `service`, or `application` |
| `--dry-run, -d` | false | Run without LLM calls (testing) |
| `--use-kilo, -k` | false | Use Kilo Agent for diagram generation |

**Enterprise Mode:**

| Flag | Default | Description |
|------|---------|-------------|
| `--with-gherkin` | true | Generate Gherkin/BDD test cases |
| `--no-gherkin` | — | Skip Gherkin test generation |
| `--with-api-spec` | true | Generate OpenAPI 3.0 specification |
| `--no-api-spec` | — | Skip OpenAPI generation |
| `--with-data-dict` | true | Generate data dictionary |
| `--no-data-dict` | — | Skip data dictionary |
| `--dashboard` | false | Launch live dashboard |
| `--dashboard-port` | 8080 | Dashboard server port |
| `--resume, -r` | — | Resume from existing output directory |
| `--refine` | — | Run refinement loop on output |
| `--refine-dry-run` | — | Evaluate completeness without fixes |

**Standard Mode:**

| Flag | Default | Description |
|------|---------|-------------|
| `--stages, -s` | all | Comma-separated stage list (1-4) |

### start_dashboard.py

```
python start_dashboard.py [OPTIONS]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--project, -p` | — | Path to project JSON (auto-starts pipeline) |
| `--port` | 8080 | Dashboard server port |
| `--config, -c` | auto | Path to configuration YAML |
| `--no-browser` | false | Don't auto-open browser |
| `--resume, -r` | — | Resume from existing output directory |

## re_config.yaml Reference

The configuration file is loaded with OmegaConf and supports variable interpolation. Below is a section-by-section reference.

### Directories

```yaml
data_dir: "re_ideas"           # Input project directory
log_dir: "logs"                # Log file directory
workspace_dir: "enterprise_output"  # Output directory
copy_data: false               # Copy input data to workspace
exp_name: "re_experiment"      # Experiment name prefix
```

### Pipeline Stages

```yaml
stages:
  stage1_max_iters: 10    # Discovery — max LLM iterations
  stage2_max_iters: 8     # Analysis — max iterations
  stage3_max_iters: 12    # Specification — max iterations
  stage4_max_iters: 6     # Validation — max iterations
  stage5_max_iters: 5     # Presentation — max iterations
```

### Agent Hyperparameters

```yaml
agent:
  type: "parallel"
  num_workers: 4
  steps: 5
  code:
    model: "anthropic/claude-opus-4.6"
    temperature: 0.7
    max_tokens: 16384
  feedback:
    model: "anthropic/claude-opus-4.6"
    temperature: 0.3
    max_tokens: 8192
  summary:
    model: "anthropic/claude-opus-4.6"
    temperature: 0.2
    max_tokens: 4096
  search:
    max_debug_depth: 3
    debug_prob: 0.5
    num_drafts: 3
```

### Generators

Each generator has its own configuration block. Common fields:

```yaml
generators:
  user_story:
    model: "anthropic/claude-opus-4.6"
    temperature: 0.7
    max_tokens: 16384

  api_spec:
    model: "anthropic/claude-opus-4.6"
    temperature: 0.5
    max_tokens: 16384
    include_error_schemas: true
    include_pagination: true

  data_dictionary:
    model: "anthropic/claude-opus-4.6"
    temperature: 0.5
    max_tokens: 16384
    enforce_audit_fields: true
    enforce_snake_case: true
    generate_junction_tables: true

  test_case:
    model: "anthropic/claude-opus-4.6"
    temperature: 0.5
    max_tokens: 16384

  ux_design:
    model: "anthropic/claude-opus-4.6"
    temperature: 0.7
    max_tokens: 16384
    max_flows: 10
    rotate_personas: true

  ui_design:
    screen_model: "anthropic/claude-opus-4.6"
    temperature: 0.7
    max_tokens: 16384
    max_screens: 40
    diversify_screens: true
    include_navigation: true

  tech_stack:
    model: "anthropic/claude-opus-4.6"
    temperature: 0.5
    max_tokens: 8192
    pin_versions: true

  realtime_spec:
    enabled: true
    model: "anthropic/claude-opus-4.6"
    temperature: 0.5
    max_tokens: 16384

  task:
    model: "anthropic/claude-opus-4.6"
    temperature: 0.5
    max_tokens: 16384

  architecture:
    enabled: true
    max_services: 20

  state_machine:
    enabled: true

  component_composition:
    enabled: true

  config_env:
    enabled: true

  test_factory:
    enabled: true
```

### Diagrams

```yaml
diagrams:
  types:
    - flowchart
    - sequenceDiagram
    - classDiagram
    - erDiagram
    - stateDiagram
    - C4Context
  output_format: "mmd"
  smart_selection: true        # Auto-select relevant diagram types
  validation:
    enabled: true
    method: "syntax"
    retry_on_error: true
    max_retries: 3
    skip_invalid: true
```

### Validation Thresholds

```yaml
validation:
  min_completeness: 0.8
  min_consistency: 0.9
  min_testability: 0.75
  min_clarity: 0.8
  min_feasibility: 0.75
  min_traceability: 0.8
```

### Quality Gates

```yaml
quality_gates:
  stage_1_min_requirements: 3
  stage_2_min_classified: 0.8
  stage_3_min_acceptance_criteria: 1
  stage_4_min_quality_score: 0.7
  stage_5_min_pages: 2
```

### Tree Search (Trace Refinement)

```yaml
treesearch:
  enabled: true
  quality_threshold: 0.80      # Global quality threshold
  debug_threshold: 0.40        # Below this → debug instead of improve
  max_iterations_per_node: 3
  requirement:
    quality_threshold: 0.85
  user_story:
    quality_threshold: 0.80
  test_case:
    quality_threshold: 0.75
```

### Self-Critique

```yaml
critique:
  model: "google/gemini-3-flash-preview"
  temperature: 0.3
```

### Wizard Agents

```yaml
wizard:
  agents:
    enabled: true
    stakeholder_team:
      model: "google/gemini-3-flash-preview"
      temperature: 0.7
    context_enricher:
      model: "google/gemini-3-flash-preview"
      temperature: 0.5
    requirement_gap_team:
      model: "google/gemini-3-flash-preview"
      temperature: 0.7
    constraint_team:
      model: "google/gemini-3-flash-preview"
      temperature: 0.5
  thresholds:
    auto_apply: 0.85           # Auto-apply suggestions above this
    user_review: 0.50          # Show for review above this
  queue:
    max_pending: 50
```

### Refinement Loop

```yaml
refinement:
  enabled: true
  max_iterations: 5
  target_score: 0.85
  rag:
    enabled: true
    embeddings_model: "text-embedding-3-small"
```

### Propagation

```yaml
propagation:
  llm_analyzer:
    model: "anthropic/claude-haiku-4.5"
```

### Presentation

```yaml
presentation:
  enabled: true
  scaffold:
    enabled: true
  screen_design:
    enabled: true
    max_screens: 40
  multi_agent:
    enabled: true
```

### Cost Tracking

```yaml
cost_tracking:
  enabled: true
  pricing:
    "anthropic/claude-opus-4.6": [5.00, 25.00]     # [input, output] per 1M tokens
    "anthropic/claude-haiku-4.5": [0.80, 4.00]
    "google/gemini-3-flash-preview": [0.10, 0.40]
    # ... additional models
```

### Performance & Error Handling

```yaml
error_handling:
  max_retries: 3

performance:
  max_concurrent_agents: 3
  stage_timeout_seconds: 600
```

### Kilo Agent

```yaml
kilo_agent:
  enabled: true
  model: "openai/gpt-5.2-codex"
  base_url: "https://openrouter.ai/api/v1"
  timeout: 300
```

## Project Input Format

The pipeline expects a JSON file as input. Place your project files in `re_ideas/`:

```json
{
  "project_name": "My Project",
  "description": "A detailed description of your project...",
  "goals": [
    "Goal 1",
    "Goal 2"
  ],
  "constraints": [
    "Must support 10k concurrent users",
    "Budget under $50k"
  ],
  "stakeholders": [
    {
      "name": "Product Owner",
      "role": "Decision maker"
    }
  ]
}
```

See `re_ideas/sample_project.json` for a complete example.
