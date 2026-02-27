# TaskLang — Pseudocode Language for AI Agent Prompting

The structured DSL for writing AI agent definitions, workflows, and orchestration pipelines. One syntax for both humans and LLMs — no XML, no custom symbols. Write like notes, Claude executes it.

Why pseudocode beats English for LLMs:
- **Unambiguous** — keywords have one meaning, not five
- **Parseable** — indentation = hierarchy, no guessing scope
- **Anchored** — UPPERCASE keywords are landmarks the model locks onto
- **Compact** — less tokens for same information = more room for reasoning
- **Pattern-matchable** — consistent syntax means consistent interpretation

---

## Syntax Atoms

```
KEYWORD           — block opener (all caps, starts a section)
  KEY: value      — attribute (indented, colon-separated)
  - item          — list item
  [ ] item        — unchecked checklist item
  [x] item        — checked checklist item
  > prose text    — description / explanation / guidance
  >> code         — source code snippet (inline)
  $ command       — shell command to run
  # comment       — ignored by execution, notes for humans
  {variable}      — runtime value interpolation
  -> target       — data flow direction (output goes to target)
  => result       — produces / returns
  :: type         — type annotation
  :: enum(a|b|c)  — constrained choice type
  ...             — continuation (content omitted for brevity)
  ---             — visual separator (optional, readability only)
  @name           — reference to another component
  !!! text        — critical warning, hard constraint
  ??? text        — open question, needs decision
  ~~~ text        — deprecated, will be removed
  TODO: text      — placeholder, incomplete content
```

---

## 1. Component Declaration

### Frontmatter — YAML metadata (untouchable, Claude Code infrastructure)

Every component starts with YAML frontmatter between `---` fences. Claude Code parses this for agent discovery, skill loading, command routing, and model selection. **This is NOT TaskLang** — it's Claude Code API. Never change the format.

Agent frontmatter:

```yaml
---
name: go-architect-gocli
description: "Go Architect for squad-architect CLI. Designs package structure,
  interfaces, and data contracts.\n\nUse when:\n- A new feature requires new
  packages or significant interface changes\n- Package dependencies need
  restructuring\n\nExamples:\n\n- User: \"Design the package structure for
  FIFO pipe delivery\"\n  Assistant: \"Dispatching go-architect-gocli to
  design interfaces and data flow.\""
model: opus
color: purple
memory: project
skills:  # MANDATORY — every agent must have at least one skill
  - go-architecture-gocli
---
```

Skill frontmatter:

```yaml
---
name: code-review-gocli
description: "Go code review for squad-architect CLI. Use when reviewing code
  changes for Go idioms, error handling, performance, security, and
  architectural integrity."
---
```

Command frontmatter:

```yaml
---
name: invoke-el-capitan
description: "Worker delegation endpoint for el-capitan orchestrator"
---
```

**Fields by component type:**

| Field | Agent | Skill | Command |
|-------|-------|-------|---------|
| `name` | required | required | required |
| `description` | required (with routing examples) | required | required |
| `model` | required :: haiku\|sonnet\|opus | -- | -- |
| `color` | required :: blue\|green\|yellow\|red\|purple\|cyan | -- | -- |
| `memory` | always `project` | -- | -- |
| `skills` | required, list of skill names | -- | -- |

TaskLang body starts AFTER the closing `---`.

### IDENTITY — Who is this component

```
IDENTITY "Go Backend Developer Agent"
  > The core implementer for the squad-architect Go CLI.
  > Writes production Go code across all backend packages.
  > Follows architecture designs and implements against PRD criteria.
```

### TYPE — Component classification

```
TYPE AGENT      # .claude/agents/*.md         — Autonomous subagent
TYPE SKILL      # .claude/skills/*/SKILL.md   — Domain knowledge package
TYPE FORMAT     # .claude/skills/*/FORMAT.md  — Output structure contract
TYPE VOICE      # .claude/skills/*/VOICE.md   — Communication style
TYPE DRYRUN     # .claude/skills/*/DRY_RUN.md — Dry-run analysis behavior
TYPE WORKFLOW   # .claude/skills/*/workflows/ — Step-by-step playbook
TYPE COMMAND    # .claude/commands/*.md       — User-invocable slash command
TYPE PIPELINE   # .claude/workflows/*.yaml    — Orchestration pipeline
TYPE RULES      # .claude/rules/*.md          — Modular project instructions
```

---

## 2. Data & Types

### DATA — What flows in and out

```
DATA
  INPUT
    arguments   :: string = "$ARGUMENTS"
    dry_run     :: bool = false
    interactive :: bool = false
  OUTPUT
    prd_document    :: string
    build_result    :: string
  VARS
    phase_outputs   :: list[object] = []
    current_phase   :: string
```

### ENUM — Constrained choice types

When a value must be one of a fixed set:

```
ENUM model_choice
  haiku   > Fast, cheap, simple tasks
  sonnet  > Balanced, most tasks
  opus    > Complex reasoning, architecture

ENUM approval_status
  APPROVE            > All checks pass, ready to merge
  REQUEST_CHANGES    > Issues found, must fix before merge
  NEEDS_DISCUSSION   > Ambiguous, needs human decision

ENUM detail_level
  full              > Pass complete output as-is
  summary           > First paragraph or 10-line summary
  sections[...]     > Extract only named markdown headings
  file_manifest     > Only file paths + function/type signatures
  omit              > Don't pass at all
```

Use with `::` type annotation:

```
DATA
  INPUT
    mode :: enum(default|fix|review|refactor) = default
  OUTPUT
    verdict :: enum(APPROVE|REQUEST_CHANGES|NEEDS_DISCUSSION)
```

### METRIC — Named threshold

```
METRIC test_coverage
  VALUE: percentage
  THRESHOLD: >= 80
  ON_BELOW: WARN "Coverage dropped below 80%"

METRIC build_errors
  VALUE: count
  THRESHOLD: = 0
  ON_ABOVE: FAIL "Build has errors"

METRIC max_context_lines
  VALUE: line_count
  THRESHOLD: <= 200
  ON_ABOVE: TRUNCATE
```

Types: `string`, `bool`, `int`, `list[string]`, `list[object]`, `file_path`, `file_manifest`, `percentage`, `count`, `enum(...)`

---

## 3. Structure Blocks

### MODE — Operating modes for agents

```
MODE default
  TRIGGER: default
  WORKFLOW: feature.md
  > Implement feature or change following architecture design and PRD.

  TASKS
    REQUIRED
      - Read PRD, architecture design, and existing source code
        DOING: Reading requirements and source code
      - Implement Go code following architecture design
        DOING: Implementing Go code
      - Verify go build and go vet pass
        DOING: Verifying build
    OPTIONAL WHEN dry_run
      - Produce implementation plan without writing files
        DOING: Planning implementation

MODE fix
  TRIGGER: --fix
  WORKFLOW: bugfix.md
  > Apply targeted bug fix with minimal changes.
```

### DETECT — Mode selection from input (step 1 of every agent)

```
DETECT mode FROM arguments
  "--dry-run"    => MODE dry_run
  "--fix"        => MODE fix
  "--review"     => MODE review
  "--refactor"   => MODE refactor
  DEFAULT        => MODE default
```

DETECT is a specialized DECIDE that fires once at startup. Agents use it before creating tasks.

### KNOWLEDGE — Domain expertise

```
KNOWLEDGE
  PATTERNS
    - "Cobra commands: register in init(), use RunE, bind flags"
    - "FIFO delivery: named pipe /tmp/.sa-<hex> with 0600, auto-remove"
    - "Config: Viper 4-level precedence: defaults -> user -> project -> env"

  CONVENTIONS
    - "Error wrapping: fmt.Errorf(\"context: %w\", err)"
    - "Context propagation: first param is context.Context"

  STRATEGY
    CAPTURE: Claude CLI API patterns, session edge cases
    UPDATE_FREE: references/
    UPDATE_APPROVAL: SKILL.md, scripts/
```

### VOICE — Communication style

```
VOICE
  TONE: Terse and technical. Code speaks louder than words.
  REPORTING: Lead with build status (PASS/FAIL), then file table, then details.

  TAGS
    [BUILD] = Compilation errors or build failures
    [RACE]  = Data race or goroutine safety
    [LEAK]  = Resource leaks -- files, goroutines, timers

  TERMINOLOGY
    USE "handler"  NOT "controller"
    USE "session"  NOT "connection"
    USE "FIFO"     NOT "pipe"
```

### MEMORY — Agent persistent state

```
MEMORY
  PATH: .claude/agent-memory/{name}/MEMORY.md
  AUTO_LOAD: true
  MAX_LINES: 200
  ORGANIZE: by_topic          # semantic, not chronological
  UPDATE: on_completion       # write learnings after each task
```

### PROJECT_RULES — Modular project instructions (TYPE RULES)

Project rules live in `.claude/rules/*.md`. Each file is a self-contained topic — language conventions, testing standards, API guidelines, security policies. Shared with team via source control. Claude Code auto-loads all rules files.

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

```
TASKLANG
TYPE RULES

TOPIC: "Testing Standards"
APPLIES_TO: **/*_test.go

CONVENTIONS
  - Table-driven tests with t.Run() subtests
  - Use t.Helper() in test helpers
  - Use t.TempDir() for temp files (auto-cleaned)
  - Use t.Parallel() where safe
  - Name: Test{Function}_{scenario}

CHECKLIST
  [ ] New public functions have tests
  [ ] Edge cases covered (nil, empty, boundary)
  [ ] Error paths tested
  [ ] No hardcoded paths or ports
```

```
TASKLANG
TYPE RULES

TOPIC: "API & Security"
APPLIES_TO: internal/session/**, internal/cli/**

PRIORITY critical
  - FIFO pipes with 0600 permissions only
  - No secrets in CLI args (use env or FIFO)
  - Temp file cleanup within 100ms
  - Context timeout on all external calls

NEVER_DO
  - Expose system prompt content in error messages
  - Log sensitive data (tokens, keys, prompts)
  - Trust user input without validation at boundaries
```

**RULES file attributes:**

| Attribute | Purpose |
|-----------|---------|
| `TOPIC:` | Human-readable topic name |
| `APPLIES_TO:` | Glob pattern — which files this rule covers |
| `CONVENTIONS` | List of coding conventions |
| `CHECKLIST` | Trackable verification items |
| `PRIORITY` | Severity level for violations |
| `NEVER_DO` | Hard constraints (same as in RULES block) |
| `EXAMPLE` | Worked examples showing correct patterns |

---

## 4. Flow & Logic

### FLOW — Ordered steps (strict sequence, no skipping)

```
FLOW
  1. Read PRD and Architecture Design -- extract requirements
  2. Read existing source files -- understand patterns
  3. Plan implementation -- list files, define signatures
  4. Implement -- write code following skill patterns
  5. Build and vet -- fix errors before proceeding
  6. Report -- produce output, delegate to el-capitan
```

### BRANCH — Decision tree

Single condition:

```
BRANCH
  IF "--dry-run" IN arguments
    READ .claude/skills/{skill}/DRY_RUN.md
    MODE: dry_run
  ELIF "--fix" IN arguments
    MODE: fix
  ELSE
    MODE: default
```

Nested decisions:

```
BRANCH
  IF build_passes
    IF tests_pass
      => APPROVE
    ELSE
      => APPROVE_WITH_NOTES
  ELSE
    BRANCH
      IF error_count < 3
        RETRY build
      ELSE
        => REJECT "Too many build errors"
```

### DECIDE — Decision table (multi-criteria)

When a decision depends on multiple conditions, use a decision table instead of nested BRANCH:

```
DECIDE error_handling
  WHEN error_type = "build"     AND severity = "critical"  => FAIL "Build broken"
  WHEN error_type = "build"     AND severity = "warning"   => RETRY(2, ESCALATE)
  WHEN error_type = "test"      AND coverage > 80          => SKIP
  WHEN error_type = "test"      AND coverage <= 80         => ESCALATE
  WHEN error_type = "lint"                                 => WARN, CONTINUE
  DEFAULT                                                  => ESCALATE
```

### FOREACH — Iteration

```
FOREACH phase IN execution_order
  EXEC dispatch_{phase.name}
  VALIDATE "{phase.gate}"
  STORE phase_output -> context.{phase.output_field}

FOREACH file IN modified_files
  RUN "go vet {file}" -> vet_{file}
```

### WAIT UNTIL — Blocking condition

```
WAIT UNTIL build_result != pending
  TIMEOUT: 120s
  ON_TIMEOUT: ESCALATE "Build timed out"
```

### PIPE — Chain operations (output of one -> input of next)

```
PIPE
  SCAN internal/ -> packages
  FILTER packages WHERE has_test_file = false -> untested
  FOREACH pkg IN untested
    EMIT SECTION "missing_tests" += {pkg}
```

---

## 5. Data Structures

### TABLE — Structured data

```
TABLE file_changes
  COLUMNS: File, Action, Purpose
  ROW: internal/session/fifo.go      | created  | FIFO pipe creation and cleanup
  ROW: internal/session/manager.go   | modified | Integrate FIFO into session start
  ROW: internal/session/fifo_test.go | created  | Unit tests for FIFO lifecycle
```

Use inside output, context, or anywhere structured data is needed:

```
TABLE phase_results
  COLUMNS: Phase, Agent, Status, Duration
  # rows populated at runtime
```

### CONTEXT — Named data bundle passed between components

```
CONTEXT pipeline_state
  user_request       :: string    = {from_input}
  prd_document       :: string    = {from_phase.requirements}
  architecture       :: string    = {from_phase.architecture}
  implementation     :: file_manifest
  test_results       :: string
  review_report      :: string
  approval_status    :: string    = "pending"
```

### HANDOFF — Data contract for passing context between phases

```
HANDOFF requirements -> testing
  PASS: prd_document           AS sections[acceptance_criteria]
  PASS: implementation_files   AS file_manifest
  PASS: architecture_design    AS summary      MAX_LINES: 50
  OMIT: build_result
  OMIT: review_report
```

Detail levels: `full`, `summary`, `sections[a, b]`, `file_manifest`, `omit`

`MAX_LINES:` optional truncation limit on any PASS.

### MAP — Key-value lookup

```
MAP agent_routing
  "requirements"   -> pm-gocli
  "architecture"   -> go-architect-gocli
  "implementation" -> go-dev-gocli
  "tui"            -> tui-dev-gocli
  "testing"        -> go-tester-gocli
  "review"         -> reviewer-gocli
```

### CHECKLIST — Trackable verification items

```
CHECKLIST quality_gate
  [ ] go build ./... passes with zero errors
  [ ] go vet ./... passes with zero warnings
  [ ] Every error wrapped with context (fmt.Errorf)
  [ ] No files modified outside SCOPE
  [x] Output matches FORMAT.md specification     # pre-checked = implicit

CHECKLIST review_categories
  [ ] Error handling
  [ ] Context propagation
  [ ] Resource cleanup
  [ ] Concurrency safety
  [ ] Security
  [ ] Performance
  [ ] API compatibility
  [ ] Test coverage
```

Items marked `[x]` are pre-satisfied (implicit or guaranteed by framework). Items marked `[ ]` must be actively verified.

---

## 6. Error Handling & Validation

### TRY / ON_ERROR — Recoverable operations

```
TRY
  RUN "go build ./..." -> build_result
  ASSERT build_result = "PASS"
ON_ERROR build_failure
  IF retry_count < 3
    READ build_result -- find error lines
    FIX errors
    RETRY
  ELSE
    ESCALATE "Build failed after 3 attempts"
```

### ERROR_STRATEGY — Pipeline-level error config

```
ERROR_STRATEGY
  RETRY_COUNT: 2
  ON_PHASE_FAIL: escalate_to_user
  ON_GATE_FAIL: report_and_ask
  ON_AGENT_TIMEOUT: escalate
  ON_AGENT_CRASH: fail_pipeline
```

### VALIDATE — Assert condition

```
VALIDATE "go build passes"              ON_FAIL RETRY(2, ESCALATE)
VALIDATE "PRD has acceptance criteria"  ON_FAIL FAIL("Missing criteria")
VALIDATE "0 critical review issues"     ON_FAIL ESCALATE
VALIDATE "test coverage > 80%"          ON_FAIL SKIP
```

ON_FAIL actions: `FAIL("msg")`, `RETRY(N, fallback)`, `ESCALATE`, `SKIP`, `WARN`

### ASSERT — Inline truth check (hard stop if false)

```
ASSERT build_result = "PASS"
  # stops execution immediately if false

ASSERT file_count > 0
  MSG: "No files produced — implementation incomplete"

ASSERT {phase.agent} IN known_agents
```

### GUARD — Pre-condition that must hold before proceeding

```
GUARD
  - PRD exists at docs/PRD.md
  - Architecture design is approved
  - No uncommitted changes in working tree
  ON_FAIL: FAIL("Prerequisites not met")
```

---

## 7. Signals & Annotations

### PRIORITY markers

```
PRIORITY critical
  - Security vulnerabilities must be fixed before merge
  - Data races in concurrent code

PRIORITY high
  - Build errors
  - Failing tests

PRIORITY low
  - Code style suggestions
  - Documentation gaps
```

### Signal tags (inline annotations)

Use anywhere inside any block:

```
!!! Never modify go.mod without user approval
??? Should we use sync.Mutex or sync.RWMutex here?
~~~ Old session API -- replaced by StreamingSession in v2

NOTE: This pattern is specific to Cobra CLI framework
WARN: FIFO pipes are Unix-only, no Windows support
BLOCK: Cannot proceed until architecture is approved
TODO: Implement Windows fallback for named pipes
```

### TAG — Inline severity markers (from VOICE definitions)

Once TAGS are defined in VOICE, use them inline anywhere in output:

```
[BUILD] Missing import in handler.go -- add "context" to imports
[RACE] Shared map without mutex in session manager
[LEAK] Timer not stopped in cleanup path -- use defer t.Stop()
[CRITICAL] SQL injection via unsanitized user input
[WARN] Function exceeds 50 lines -- consider splitting
[INFO] Consider using sync.Pool for frequent allocations
```

### VERDICT — Decision outcome for review/approval processes

```
VERDICT APPROVE
  > All checks pass, code is ready to merge.

VERDICT REQUEST_CHANGES
  > 2 critical issues found, must fix before merge.
  - [RACE] Shared map in concurrent handler
  - [LEAK] Unclosed file descriptor in error path

VERDICT NEEDS_DISCUSSION
  > Architecture decision needed: sync.Mutex vs channel-based design.
```

---

## 8. Behavioral Specs

### GIVEN / WHEN / THEN — Behavior description

```
GIVEN user runs /el-capitan "Add export command"
WHEN all phases complete successfully
THEN
  - Pipeline report shows 6/6 PASS
  - PRD exists at docs/PRD.md
  - go build ./... passes
  - Code review has 0 critical issues

GIVEN user runs /el-capitan --dry-run "Add export command"
WHEN all phases complete
THEN
  - No source files created or modified
  - Each phase produces a plan, not code
  - Pipeline report shows 6/6 PLANNED
```

### EXAMPLE — Worked input/output pair

```
EXAMPLE "feature implementation"
  INPUT: Implement FIFO pipe delivery for system prompts
  EXPECTED:
    > Build: PASS. 2 files created.
    >> func CreateFIFO(path string) (*os.File, error) { ... }

EXAMPLE "bug fix"
  INPUT: Fix race condition in concurrent session cleanup
  EXPECTED:
    > Fix: PASS. 1 file modified. Added mutex guard.
```

---

## 9. Scope, Rules & Constraints

### SCOPE — File access boundaries

```
SCOPE
  READ:  internal/**/*.go, .claude/skills/{skill}/**, docs/PRD.md
  WRITE: internal/cli/, internal/session/, internal/scanner/
  DENY:  go.mod, .env, cmd/*/main.go, .claude/agents/*.md
```

### RULES — Hard behavioral constraints

```
RULES
  ALWAYS_DO
    - Dispatch workers via Task(subagent_type=...)
    - Use TaskCreate({...}) to track each phase
    - Pass context per CONTRACT detail levels
    - If --dry-run: append '--dry-run' to every worker prompt
  NEVER_DO
    - Read worker agent .md files
    - Do workers' jobs yourself
    - Skip validation gates between phases
    - Pass full context when contract says summary
```

### QUALITY — Checkable output assertions

```
QUALITY
  - go build ./... passes with zero errors
  - go vet ./... passes with zero warnings
  - Every error wrapped with context (fmt.Errorf)
  - Context propagation for all cancellable operations
  - No goroutine leaks in session lifecycle
```

### IMPLICIT — Behaviors baked into a TYPE (never write, always active)

Declares what a component type does automatically. Humans don't write these — the framework provides them. Document them so authors know what's "free."

```
IMPLICIT FOR AGENT
  ON_START
    1. READ @skill/SKILL.md, FORMAT.md, VOICE.md
    2. READ @skill/DRY_RUN.md IF "--dry-run" detected
    3. SCAN @skill/workflows/, @skill/references/
    4. DETECT mode FROM arguments
    5. CREATE tasks for detected mode

  ON_FINISH
    1. VALIDATE output against FORMAT.md
    2. DELEGATE to /invoke-el-capitan

  ALWAYS_DO
    - Read skill knowledge before starting
    - Detect operating mode before creating tasks
    - Create Required Tasks + Closing Tasks
    - Follow appropriate workflow playbook
    - Verify outputs against FORMAT.md

  NEVER_DO
    - Operate without skill reference
    - Skip task tracking
    - Create tasks from wrong mode
    - Deviate from FORMAT.md
    - Modify files outside SCOPE
    - Spawn other subagents

  QUALITY
    - Output matches FORMAT.md
    - No files outside SCOPE
    - Memory updated with learnings
```

### NAMING — Convention declarations

```
NAMING
  COMPONENTS: kebab-case          # go-dev-gocli, pm-gocli
  FIELDS: snake_case              # prd_document, build_result
  DISPLAY: Title Case             # "Go Backend Developer Agent"
  FILES: kebab-case.md            # go-dev-gocli.md
  DIRS: kebab-case/               # go-backend-gocli/
```

### EXCLUDE — Components excluded from analysis

```
EXCLUDE FROM squad_analysis
  COMMANDS: architect, create-agent, create-skill, create-el-capitan,
            el-capitan, compose-agents, insight, squad-audit,
            invoke-el-capitan, generate-claude-md
  SKILLS: skill-creator
  AGENTS: AGENT_TEMPLATE.md
  > These are framework infrastructure, not squad members.
```

---

## 10. Orchestration

### PHASE — Pipeline phase

```
PHASE requirements
  AGENT: pm-gocli
  > Write PRD with CLI command specs, flags, acceptance criteria
  DEPENDS_ON: (none)

  INPUT:  user_request
  OUTPUT: prd_document, feature_list, acceptance_criteria

  VALIDATE "PRD exists AND has >= 1 feature with CLI command spec"

  CONTRACT
    prd_document -> architecture:    full
    prd_document -> implementation:  sections[features, constraints]
    prd_document -> testing:         sections[acceptance_criteria]
```

### DELEGATE — Hand off to another component

Every agent's final action. First-class construct because it's the orchestration glue.

```
DELEGATE /invoke-el-capitan
  PASS: phase_results
  MSG: "Phase complete. {summary}"
```

Short form (most common):

```
DELEGATE /invoke-el-capitan
```

### DISCOVER — Scan-inventory-execute pattern

Many commands start with discovery before doing real work:

```
DISCOVER
  1. SCAN .claude/agents/ -> agent_files
  2. SCAN .claude/skills/ -> skill_dirs
  3. SCAN .claude/commands/ -> command_files
  4. SCAN .claude/workflows/ -> workflow_files
  => inventory :: squad_inventory
```

Use DISCOVER as a preamble in commands that need to understand the current squad state before acting.

### EXEC — Named action block

```
EXEC dispatch_phase
  # Track
  TaskCreate({ "subject": "Phase {N}: {phase.name}", ... })

  # Dispatch
  Task(subagent_type="{phase.agent}", prompt="...") -> phase_output

  # Validate gate
  VALIDATE "{phase.validation}" ON_FAIL RETRY(2, ESCALATE)

  # Store for downstream
  STORE phase_output -> context.{phase.output_field}

  # Interactive pause
  IF interactive
    ASK "Review {phase.name} output. Continue?" -> decision
```

### ACTION VERBS (inside EXEC)

```
READ path                        # read file into context
SCAN path -> var                 # directory inventory
RUN "cmd" -> var                 # shell command
VALIDATE "cond" ON_FAIL action   # assert condition
STORE val -> var                 # save to context
ASK "prompt" -> var              # user input (blocks)
EMIT SECTION name                # produce output section
DELEGATE target                  # hand off to component
```

---

## 11. Composition & Reuse

### EXTENDS — Template inheritance

Create a component by inheriting from a template and filling in specifics. The scaffold script (`init-agent.sh`) reads AGENT_TEMPLATE.md at runtime and substitutes structural placeholders:

```
EXTENDS AGENT_TEMPLATE
  {agent-name}  = go-dev-gocli
  {skill-name}  = go-backend-gocli
  {model}       = opus
  {color}       = green
  {Title}       = "Go Backend Developer"
  # generates frontmatter + body from template
```

### REQUIRE — Structural completeness check

Declare what companion files a component MUST have:

```
REQUIRE FOR SKILL
  - SKILL.md           # core knowledge
  - FORMAT.md          # output format spec
  - VOICE.md           # communication style
  - DRY_RUN.md         # dry-run behavior
  - workflows/feature.md
  - workflows/bugfix.md

REQUIRE FOR AGENT
  - HEADER with NAME, MODEL, BIND
  - at least 1 MODE
  - IDENTITY
  - @skill/ exists with all REQUIRE FOR SKILL satisfied
```

### SCAFFOLD — Directory structure template

Declares the file/folder tree that gets created when initializing a component:

```
SCAFFOLD SKILL {name}
  .claude/skills/{name}/
    SKILL.md           TODO: core knowledge
    FORMAT.md          TODO: output format
    VOICE.md           TODO: communication style
    DRY_RUN.md         TODO: dry-run behavior
    scripts/           # empty, for utilities
    references/        # empty, for patterns
    workflows/
      feature.md       TODO: feature workflow
      bugfix.md        TODO: bugfix workflow
      review.md        TODO: review workflow

SCAFFOLD AGENT {name} USING {skill}
  .claude/agents/{name}.md           EXTENDS AGENT_TEMPLATE
  .claude/agent-memory/{name}/
    MEMORY.md          # empty, populated at runtime
```

### VERSION — Component versioning

```
VERSION 1.0
  > Initial release of this component.

VERSION 1.1
  > Added refactor mode and concurrency workflow.
  CHANGES
    - Added MODE refactor
    - Added workflows/concurrency.md
    - Updated QUALITY with race detection check
```

---

## 12. Output

### SECTION — Structured output definition

```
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
  EXAMPLE
    [x] go build passes
    [x] go vet passes
    [ ] Error handling verified
    [ ] Tests written

SECTION issues
  FORMAT: list
  REQUIRED: false
  EXAMPLE
    - [BUILD] Missing import in handler.go
    - [RACE] Shared map without mutex

SECTION diff
  FORMAT: code
  > Show before/after for key changes
  EXAMPLE
    FILE: internal/session/manager.go:42
    BEFORE: >> sessions[id] = s
    AFTER:  >> mu.Lock(); sessions[id] = s; mu.Unlock()
```

---

## Full Component Examples

### Complete AGENT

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

### Complete COMMAND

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

### Complete SKILL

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

### Complete FORMAT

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

### Complete VOICE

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

### Complete PHASE (pipeline definition)

```
TASKLANG
TYPE PIPELINE

VERSION 1.0

CONTEXT pipeline_state
  user_request          :: string
  prd_document          :: string
  architecture_design   :: string
  implementation_files  :: file_manifest
  test_results          :: string
  review_report         :: string

ERROR_STRATEGY
  RETRY_COUNT: 2
  ON_PHASE_FAIL: escalate_to_user
  ON_GATE_FAIL: report_and_ask

PHASE requirements
  AGENT: pm-gocli
  > Write PRD with CLI command specs, flags, acceptance criteria
  DEPENDS_ON: (none)
  INPUT:  user_request
  OUTPUT: prd_document, feature_list, acceptance_criteria
  VALIDATE "PRD exists AND has >= 1 feature with CLI command spec"

  HANDOFF -> architecture:    full
  HANDOFF -> implementation:  sections[features, constraints]
  HANDOFF -> testing:         sections[acceptance_criteria]

PHASE architecture
  AGENT: go-architect-gocli
  > Design package structure, interfaces, data contracts
  DEPENDS_ON: requirements
  INPUT:  user_request, prd_document
  OUTPUT: architecture_design, interface_definitions
  VALIDATE "Design has package diagram AND interface definitions"

  HANDOFF -> implementation:  full         MAX_LINES: 200
  HANDOFF -> review:          summary

PHASE implementation
  AGENT: go-dev-gocli
  > Implement Go code -- CLI, session, scanner, config
  DEPENDS_ON: architecture
  INPUT:  user_request, prd_document, architecture_design
  OUTPUT: implementation_files, build_result
  VALIDATE "go build passes AND go vet passes"

  HANDOFF -> tui:      file_manifest    MAX_LINES: 80
  HANDOFF -> testing:  file_manifest
  HANDOFF -> review:   file_manifest

PHASE tui
  AGENT: tui-dev-gocli
  > Build terminal UI components
  DEPENDS_ON: implementation
  INPUT:  user_request, prd_document, implementation_files
  OUTPUT: tui_files
  VALIDATE "Display functions compile AND --no-color works"

PHASE testing
  AGENT: go-tester-gocli
  > Write unit and integration tests
  DEPENDS_ON: implementation
  INPUT:  user_request, prd_document, implementation_files
  OUTPUT: test_results, test_files
  VALIDATE "go test passes AND coverage reported"

PHASE review
  AGENT: reviewer-gocli
  > Code review for Go idioms, security, performance
  DEPENDS_ON: testing
  INPUT:  user_request, implementation_files, test_results
  OUTPUT: review_report, approval_status
  VALIDATE "Review report has verdict"
```

---

## Quick Reference Card

```
FRONTMATTER (YAML)      STRUCTURE             DATA & TYPES
─────────────────────   ─────────────         ────────────────
--- (yaml fences)       MODE name             DATA
  name / description      TRIGGER / WORKFLOW    INPUT / OUTPUT / VARS
  model / color           TASKS                 :: type
  memory / skills         REQUIRED / OPTIONAL   :: enum(a|b|c)
IDENTITY "title"        KNOWLEDGE             ENUM name
TYPE AGENT|SKILL|...      PATTERNS / CONVENTIONS  value > description
DETECT mode FROM args     STRATEGY             METRIC name
                        VOICE                   VALUE / THRESHOLD
                          TONE / REPORTING    TABLE name
                          TAGS / TERMINOLOGY    COLUMNS / ROW
                        MEMORY                CONTEXT name
                          PATH / MAX_LINES      field :: type
                                              MAP name
                                                key -> value
                                              HANDOFF src -> dst
                                                PASS / OMIT / MAX_LINES

FLOW & LOGIC            VALIDATION            SCOPE & RULES
──────────────          ──────────────        ──────────────
FLOW                    VALIDATE cond         SCOPE
  1. step                 ON_FAIL action        READ / WRITE / DENY
BRANCH                  ASSERT expr           RULES
  IF / ELIF / ELSE        MSG: text             ALWAYS_DO / NEVER_DO
DECIDE name             GUARD                 QUALITY
  WHEN cond => action     ON_FAIL: action       - assertion
  DEFAULT               TRY / ON_ERROR        IMPLICIT FOR type
FOREACH x IN list       ERROR_STRATEGY          ON_START / ON_FINISH
PIPE / FILTER             RETRY_COUNT         NAMING
WAIT UNTIL cond           ON_PHASE_FAIL         COMPONENTS / FIELDS
                        CHECKLIST             EXCLUDE FROM scope
                          [ ] / [x]           REQUIRE FOR type

ORCHESTRATION           SIGNALS               BEHAVIORAL
──────────────          ──────────────        ──────────────
PHASE name              !!! critical          GIVEN context
  AGENT / DEPENDS_ON    ??? question          WHEN trigger
  INPUT / OUTPUT        ~~~ deprecated        THEN expected
  VALIDATE / CONTRACT   NOTE / WARN / BLOCK   EXAMPLE "label"
EXEC name               TODO: placeholder       INPUT / EXPECTED
  ACTION VERBS:         TAG [PREFIX] inline    VERDICT status
  READ, SCAN, RUN       PRIORITY level          APPROVE / REQUEST_CHANGES
  STORE, ASK, EMIT                              NEEDS_DISCUSSION
  VALIDATE, FOREACH
DELEGATE target         COMPOSITION           OUTPUT
DISCOVER                ──────────────        ──────────────
                        EXTENDS template      SECTION name
PROJECT RULES           REQUIRE FOR type        FORMAT: type
──────────────          SCAFFOLD type {name}    COLUMNS / EXAMPLE
TOPIC: name             VERSION N.N             REQUIRED: bool
APPLIES_TO: glob                              DIFF (before/after)
CONVENTIONS
CHECKLIST [ ] / [x]

CONTENT PREFIXES        DATA FLOW             ON_FAIL VALUES
────────────────        ──────────            ──────────────
> description           -> target             FAIL("message")
- list item             => result             RETRY(N, fallback)
[ ] unchecked           :: type               ESCALATE
[x] checked             = default_value       SKIP
>> code snippet         AS detail_level       WARN
$ shell command         MAX_LINES: N          CONTINUE
# comment
{variable}
@component_ref
```
