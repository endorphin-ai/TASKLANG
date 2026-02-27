# TaskLang

![TaskLang](docs/tasklang.jpg)

**A Language for AI and Humans**

TaskLang is a strict, structured prompt language designed for Large Language Models (LLMs).

It is not a programming language.
It is not a runtime.
It is not an external executor.

TaskLang is a procedural prompt DSL that LLMs can interpret and execute directly inside chat environments.

Its purpose is to replace ambiguous natural-language prompts with ordered, deterministic, structured instructions.

---

## Why TaskLang?

Natural language prompts are flexible but imprecise:

- LLMs may reorder steps.
- Constraints may be ignored.
- Conditions may not be evaluated consistently.
- Multi-step workflows may skip validation.

TaskLang introduces:

- **Explicit data contracts** — inputs and outputs are declared, typed, and constrained
- **Ordered execution flow** — steps execute in declared order, no reordering
- **Tool and file policies** — SCOPE controls what can be read, written, or denied
- **Structured step execution** — FLOW, BRANCH, FOREACH, DECIDE, PIPE
- **Deterministic output patterns** — SECTION + FORMAT.md = predictable output shape

It turns "prompting" into something closer to a controlled procedure.

---

## Core Principles

1. **LLM-native** — no external executor required. The model reads and follows TaskLang directly.
2. **Ordered** — steps execute in declared order. FLOW is sequential. No implicit reordering.
3. **Explicit data layer** — DATA declares inputs, outputs, and variables with types.
4. **Policy-driven** — SCOPE constrains file access. RULES enforce behavioral boundaries.
5. **Auditable** — CHECKLIST, VALIDATE, and ASSERT produce verifiable execution traces.
6. **Composable** — powers skills, pipelines, multi-agent orchestration, and project rules.

---

## Syntax Overview

TaskLang uses UPPERCASE keywords as structural landmarks, indentation for hierarchy, and a small set of prefixes for different content types:

```
KEYWORD           — block opener (all caps, starts a section)
  KEY: value      — attribute (indented, colon-separated)
  - item          — list item
  [ ] item        — unchecked checklist item
  > prose text    — description / explanation / guidance
  >> code         — source code snippet
  $ command       — shell command
  # comment       — ignored by execution
  {variable}      — runtime value interpolation
  -> target       — data flow direction
  => result       — produces / returns
  :: type         — type annotation
  @name           — reference to another component
  !!! text        — critical warning, hard constraint
```

---

## What TaskLang Defines

### Component Types

| Type | File Location | Purpose |
|------|--------------|---------|
| `AGENT` | `.claude/agents/*.md` | Autonomous worker with own model and context |
| `SKILL` | `.claude/skills/*/SKILL.md` | Domain knowledge package |
| `FORMAT` | `.claude/skills/*/FORMAT.md` | Output structure contract |
| `VOICE` | `.claude/skills/*/VOICE.md` | Communication style guide |
| `WORKFLOW` | `.claude/skills/*/workflows/*.md` | Step-by-step playbook |
| `COMMAND` | `.claude/commands/*.md` | User-invocable slash command |
| `PIPELINE` | `.claude/workflows/*.yaml` | Multi-agent orchestration pipeline |
| `RULES` | `.claude/rules/*.md` | Modular project instructions |

### Core Building Blocks

| Block | Purpose | Example |
|-------|---------|---------|
| `IDENTITY` | Who is this component | `IDENTITY "Go Backend Developer"` |
| `DATA` | Typed inputs, outputs, variables | `arguments :: string = "$ARGUMENTS"` |
| `MODE` | Operating modes with triggers | `MODE fix` / `TRIGGER: --fix` |
| `DETECT` | Mode selection from input | `DETECT mode FROM arguments` |
| `FLOW` | Ordered execution steps | `1. Read → 2. Plan → 3. Build` |
| `BRANCH` | Decision tree | `IF / ELIF / ELSE` |
| `FOREACH` | Iteration | `FOREACH phase IN execution_order` |
| `KNOWLEDGE` | Domain patterns and conventions | `PATTERNS`, `CONVENTIONS`, `STRATEGY` |
| `SCOPE` | File access boundaries | `READ: ... / WRITE: ... / DENY: ...` |
| `RULES` | Hard behavioral constraints | `ALWAYS_DO` / `NEVER_DO` |
| `VALIDATE` | Assert condition with failure action | `ON_FAIL RETRY(2, ESCALATE)` |
| `SECTION` | Structured output definition | `FORMAT: table` / `COLUMNS: ...` |

---

## Example: A Complete Agent in TaskLang

```yaml
---
name: go-dev
description: "Go Backend Developer. Use when implementing features or fixing bugs."
model: opus
skills:
  - go-backend
---
```

```
TASKLANG
TYPE AGENT

IDENTITY "Go Backend Developer"
  > Writes production Go code. Follows architecture designs and PRD criteria.

DETECT mode FROM arguments
  "--fix"     => MODE fix
  "--dry-run" => MODE dry_run
  DEFAULT     => MODE default

MODE default
  WORKFLOW: feature.md
  TASKS
    REQUIRED
      - Read PRD and architecture design
        DOING: Reading requirements
      - Implement Go code
        DOING: Implementing
      - Verify build passes
        DOING: Verifying build

SCOPE
  READ:  internal/**/*.go, docs/PRD.md
  WRITE: internal/cli/, internal/session/
  DENY:  go.mod, .env

RULES
  ALWAYS_DO
    - Wrap errors with context: fmt.Errorf("op: %w", err)
    - Pass context.Context for cancellable operations
  NEVER_DO
    - Modify files outside SCOPE
    - Skip build verification
```

---

## Example: Pipeline Orchestration

```
PHASE requirements
  AGENT: pm
  INPUT:  user_request
  OUTPUT: prd_document
  VALIDATE "PRD has acceptance criteria"

  HANDOFF -> architecture: full
  HANDOFF -> testing: sections[acceptance_criteria]

PHASE architecture
  AGENT: architect
  DEPENDS_ON: requirements
  INPUT:  user_request, prd_document
  OUTPUT: architecture_design
  VALIDATE "Design has interfaces defined"

PHASE implementation
  AGENT: dev
  DEPENDS_ON: architecture
  INPUT:  prd_document, architecture_design
  OUTPUT: implementation_files
  VALIDATE "build passes"
```

---

## Example: Project Rules

```
TASKLANG
TYPE RULES

TOPIC: "Error Handling"
APPLIES_TO: **/*.go

CONVENTIONS
  - Always wrap errors: fmt.Errorf("context: %w", err)
  - Never ignore errors: no _ = doSomething()
  - Use sentinel errors for expected cases

CHECKLIST
  [ ] New functions return errors where appropriate
  [ ] Error paths tested
  [ ] No bare panic() calls
```

---

## What's in This Repository

### Language Specification

| File | Description |
|------|-------------|
| `.claude/TASKLANG.md` | Complete language specification with all keywords, syntax, and examples |

### TaskLang Skill

The `tasklang` skill teaches agents how to write, review, and refactor TaskLang definitions:

```
.claude/skills/tasklang/
  SKILL.md                          — Core knowledge: syntax rules, patterns, conventions
  FORMAT.md                         — Output format for TaskLang documents
  VOICE.md                          — Communication style for TaskLang authoring
  DRY_RUN.md                        — Analysis mode behavior
  references/
    quick-reference.md              — Cheat sheet of all keywords
    anti-patterns.md                — Common mistakes and how to fix them
    complete-examples.md            — Full worked examples of every component type
  workflows/
    feature.md                      — Write new TaskLang components
    bugfix.md                       — Fix broken TaskLang definitions
    refactor.md                     — Restructure existing TaskLang
    review.md                       — Review TaskLang for correctness
    write-agent.md                  — Step-by-step: create an agent definition
    write-command.md                — Step-by-step: create a command definition
    write-skill.md                  — Step-by-step: create a skill definition
    write-pipeline.md               — Step-by-step: create a pipeline definition
```

### Superhuman Agent

A meta-cognitive agent that combines four skills into one that thinks before acting:

```
.claude/agents/superhuman.md        — Agent definition (TaskLang)
```

**Skills used by Superhuman:**

| Skill | Purpose |
|-------|---------|
| `brainstorming` | Explore design alternatives before building |
| `what-context-needed` | Identify what files/knowledge are needed before acting |
| `context-map` | Map codebase impact before making changes |
| `tool-creation` | Create scripts/tools when capability gaps are found |

### Skill Creator

A meta-skill for creating new skills:

```
.claude/skills/skill-creator/
  SKILL.md                          — 6-step skill creation workflow
  LICENSE.txt                       — License
  references/
    output-patterns.md              — Example skill outputs
    workflows.md                    — Workflow writing guide
  scripts/
    init_skill.py                   — Scaffold a new skill directory
    package_skill.py                — Package a skill for distribution
    quick_validate.py               — Validate skill structure
```

### Commands

| Command | Description |
|---------|-------------|
| `/invoke-superhuman` | Dispatch the Superhuman agent with mode flags |
| `/create-skill` | Create a new skill using scaffold + skill-creator guidance |
| `/reflect` | Discover skill candidates from repeating session patterns |

### Binary

| File | Description |
|------|-------------|
| `bin/squad-architect` | Compiled Go CLI binary (macOS arm64) for AI agent squad orchestration |

---

## Quick Start

### Use the TaskLang Skill

Drop the `.claude/skills/tasklang/` directory into your Claude Code project. Any agent with `skills: [tasklang]` in its frontmatter can write correct TaskLang.

### Use the Superhuman Agent

Drop `.claude/agents/superhuman.md` and its four skill directories into your project. Invoke via:

```
/invoke-superhuman Add authentication to the API
/invoke-superhuman --brainstorm Design a caching layer
/invoke-superhuman --map Refactor the session module
/invoke-superhuman --create-tool Bulk-process CSV files
/invoke-superhuman --dry-run Add real-time notifications
```

### Create New Skills

```
/create-skill my-new-skill
```

### Write TaskLang from Scratch

Read `.claude/TASKLANG.md` for the complete specification. Start with:

```
TASKLANG
TYPE AGENT

IDENTITY "Your Agent Name"
  > What this agent does.

DETECT mode FROM arguments
  DEFAULT => MODE default

MODE default
  WORKFLOW: feature.md
  TASKS
    REQUIRED
      - Do the thing
        DOING: Doing the thing
```

---

## Full Keyword Reference

See `.claude/TASKLANG.md` for the complete specification, or `.claude/skills/tasklang/references/quick-reference.md` for the cheat sheet.

```
STRUCTURE          FLOW & LOGIC        DATA & TYPES        ORCHESTRATION
────────────       ────────────        ────────────        ──────────────
IDENTITY           FLOW                DATA                PHASE
TYPE               BRANCH              ENUM                DELEGATE
MODE               DECIDE              METRIC              DISCOVER
DETECT             FOREACH             TABLE               EXEC
KNOWLEDGE          PIPE                CONTEXT             HANDOFF
VOICE              WAIT UNTIL          MAP
MEMORY             TRY / ON_ERROR      CHECKLIST

SCOPE & RULES      VALIDATION          OUTPUT              COMPOSITION
────────────       ────────────        ────────────        ──────────────
SCOPE              VALIDATE            SECTION             EXTENDS
RULES              ASSERT              VERDICT             REQUIRE
QUALITY            GUARD                                   SCAFFOLD
IMPLICIT           ERROR_STRATEGY                          VERSION
NAMING
EXCLUDE
```

---

## License

See individual component LICENSE files where applicable.
