# Complete TaskLang Component Examples

Gold-standard examples for each component type. Use these as templates when writing new components.

---

## Complete AGENT

```yaml
---
name: go-dev-gocli
description: "Go Backend Developer for squad-architect CLI.
  Use when implementing CLI commands, session management,
  scanning, config, or embedded assets."
model: opus
color: green
memory: project
skills:
  - go-backend-gocli
---
```

```
TASKLANG
TYPE AGENT

IDENTITY "Go Backend Developer Agent"
  > The core implementer for the squad-architect Go CLI.
  > Writes production Go code across all backend packages.

DETECT mode FROM arguments
  "--dry-run"  => MODE dry_run
  "--fix"      => MODE fix
  DEFAULT      => MODE default

MODE default
  TRIGGER: default
  WORKFLOW: feature.md
  > Implement feature following architecture design and PRD.

  TASKS
    REQUIRED
      - Read PRD, architecture design, and source code
        DOING: Reading requirements
      - Implement Go code following architecture design
        DOING: Implementing
      - Verify go build and go vet pass
        DOING: Verifying build

MODE fix
  TRIGGER: --fix
  WORKFLOW: bugfix.md
  > Apply targeted bug fix with minimal changes.

  TASKS
    REQUIRED
      - Trace bug to root cause
        DOING: Tracing bug
      - Apply minimal fix
        DOING: Applying fix

QUALITY
  - go build ./... passes
  - go vet ./... passes
  - Every error wrapped with context
  - Context propagation for cancellable ops

SCOPE
  READ:  internal/**/*.go, docs/PRD.md
  WRITE: internal/cli/, internal/session/, internal/scanner/
  DENY:  go.mod, .env, cmd/*/main.go

MEMORY
  PATH: .claude/agent-memory/go-dev-gocli/MEMORY.md
  AUTO_LOAD: true
  MAX_LINES: 200

RULES
  NEVER_DO
    - Overwrite docs/ROADMAP.md -- read first, then APPEND

# implicit: DELEGATE /invoke-el-capitan on completion
```

---

## Complete COMMAND

```yaml
---
name: el-capitan
description: "Orchestrate the full gocli development pipeline"
---
```

```
TASKLANG
TYPE COMMAND

IDENTITY "El-Capitan Pipeline Orchestrator"
  > Dispatch worker agents in dependency order.
  > Validate gates between phases. Produce pipeline report.

DATA
  INPUT
    arguments   :: string = "$ARGUMENTS"
    dry_run     :: bool = false
    interactive :: bool = false
  VARS
    user_request    :: string
    phase_outputs   :: list[object] = []

CONTEXT pipeline_state
  user_request       :: string
  prd_document       :: string
  architecture       :: string
  implementation     :: file_manifest
  test_results       :: string
  review_report      :: string

MAP agent_routing
  "requirements"   -> pm-gocli
  "architecture"   -> go-architect-gocli
  "implementation" -> go-dev-gocli
  "tui"            -> tui-dev-gocli
  "testing"        -> go-tester-gocli
  "review"         -> reviewer-gocli

ERROR_STRATEGY
  RETRY_COUNT: 2
  ON_PHASE_FAIL: escalate_to_user
  ON_GATE_FAIL: report_and_ask

FLOW
  1. Parse $ARGUMENTS -- extract user_request, detect flags
  2. DISCOVER
       SCAN .claude/workflows/ -> workflow_files
       READ workflow YAML
  3. Build execution order from depends_on graph
  4. FOREACH phase IN execution_order
       EXEC dispatch_phase
  5. Produce final pipeline report

EXEC dispatch_phase
  TaskCreate({ "subject": "Phase {N}: {phase.name}", ... })
  Task(subagent_type="{phase.agent}", prompt="...") -> phase_output
  VALIDATE "{phase.validation}" ON_FAIL RETRY(2, ESCALATE)
  STORE phase_output -> context.{phase.output_field}
  IF interactive
    ASK "Review {phase.name}. Continue?" -> decision

RULES
  ALWAYS_DO
    - Dispatch via Task(subagent_type=...) -- real subagent
    - Track each phase with TaskCreate({...})
    - Pass context per CONTRACT detail levels
    - If --dry-run: append '--dry-run' to every worker prompt
  NEVER_DO
    - Read worker agent .md files
    - Do workers' jobs yourself
    - Skip validation gates
    - Pass full context when contract says summary

GIVEN user runs /el-capitan "Add export command"
WHEN all 6 phases pass
THEN
  - Pipeline report: 6/6 PASS
  - PRD at docs/PRD.md
  - go build passes
  - 0 critical review issues
```

---

## Complete SKILL (SKILL.md)

```yaml
---
name: go-backend-gocli
description: "Go backend development for squad-architect CLI"
---
```

```
TASKLANG
TYPE SKILL

KNOWLEDGE
  PATTERNS
    - "Cobra commands: register in init(), use RunE, bind flags"
    - "Session management: Config struct -> buildArgs() -> exec.CommandContext()"
    - "FIFO delivery: named pipe /tmp/.sa-<hex> with 0600, auto-remove"
    - "go:embed: //go:embed architect filesystem, lazy singletons via sync.Once"
    - "Config: Viper 4-level precedence: defaults -> user -> project -> env"

  CONVENTIONS
    - "Error wrapping: fmt.Errorf(\"context: %w\", err)"
    - "Context propagation: first param is context.Context"
    - "Timeouts: all Claude sessions use context.WithTimeout"
    - "Package boundaries: cli/ calls others. Never import cli/ from elsewhere"

  STRATEGY
    CAPTURE: Claude CLI API patterns, session edge cases
    UPDATE_FREE: references/
    UPDATE_APPROVAL: SKILL.md, scripts/

REQUIRE
  - FORMAT.md
  - VOICE.md
  - DRY_RUN.md
  - workflows/feature.md
  - workflows/bugfix.md
```

---

## Complete FORMAT (FORMAT.md)

```
TASKLANG
TYPE FORMAT

SECTION summary
  FORMAT: prose
  > 1-3 sentences: feature name, packages touched, compile status

SECTION files
  FORMAT: table
  COLUMNS: File, Purpose, Status

SECTION build_verification
  FORMAT: list
  EXAMPLE
    - `go build ./...` -- PASS
    - `go vet ./...` -- PASS

SECTION quality_checklist
  FORMAT: checklist

SECTION issues
  FORMAT: list
  REQUIRED: false
  EXAMPLE
    - [BUILD] Missing import in handler.go
```

---

## Complete VOICE (VOICE.md)

```
TASKLANG
TYPE VOICE

VOICE
  TONE: Terse and technical. Code speaks louder than words.
  REPORTING: Lead with build status (PASS/FAIL), then file table, then details.

  TAGS
    [BUILD] = Compilation errors or build failures
    [RACE]  = Data race or goroutine safety
    [LEAK]  = Resource leaks -- files, goroutines, timers
    [API]   = Claude Code CLI API issues

  TERMINOLOGY
    USE "handler"  NOT "controller"
    USE "session"  NOT "connection"
    USE "event"    NOT "message"
    USE "FIFO"     NOT "pipe"
```

---

## Complete PIPELINE (YAML)

```yaml
workflow_definition:
  name: gocli
  description: "End-to-end development pipeline"
  version: "1.0"

  phases:
    - name: requirements
      agent: pm-gocli
      description: "Write PRD with CLI command specs"
      input: [user_request]
      output: [prd_document, feature_list, acceptance_criteria]
      validation: "PRD exists AND has >= 1 feature"
      depends_on: []

    - name: architecture
      agent: go-architect-gocli
      description: "Design package structure and interfaces"
      input: [user_request, prd_document]
      output: [architecture_design, interface_definitions]
      validation: "Design has interfaces AND no dependency cycles"
      depends_on: [requirements]

    - name: implementation
      agent: go-dev-gocli
      description: "Implement Go code"
      input: [user_request, prd_document, architecture_design]
      output: [implementation_files, build_result]
      validation: "go build passes AND go vet passes"
      depends_on: [architecture]

  error_handling:
    retry_count: 2
    on_failure: "escalate_to_user"
    on_gate_failure: "report_and_ask"

  context_schema:
    user_request: "string — original feature request"
    prd_document: "string — PRD with CLI specs"
    architecture_design: "string — package layout"

  context_contracts:
    prd_document:
      max_lines: 200
      producer: requirements
      consumers:
        architecture: { detail_level: full }
        implementation: { detail_level: "sections[features, constraints]" }
```

---

## Complete PROJECT RULES

```
TASKLANG
TYPE RULES

TOPIC: "Go Error Handling"
APPLIES_TO: internal/**/*.go

CONVENTIONS
  - Always wrap errors: fmt.Errorf("context: %w", err)
  - Never ignore errors: no _ = doSomething()
  - Use sentinel errors for expected cases: var ErrNotFound = errors.New(...)
  - Log at the boundary, wrap at every layer

EXAMPLE "correct error wrapping"
  INPUT: function that reads config and opens DB
  EXPECTED:
    >> func Init(path string) error {
    >>     cfg, err := LoadConfig(path)
    >>     if err != nil {
    >>         return fmt.Errorf("init: load config: %w", err)
    >>     }
    >>     db, err := OpenDB(cfg.DSN)
    >>     if err != nil {
    >>         return fmt.Errorf("init: open db: %w", err)
    >>     }
    >> }
```
