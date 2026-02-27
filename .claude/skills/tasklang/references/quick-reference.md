# TaskLang Quick Reference Card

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

## Frontmatter Fields by Component Type

| Field | Agent | Skill | Command |
|-------|-------|-------|---------|
| `name` | required | required | required |
| `description` | required (with routing examples) | required | required |
| `model` | required :: haiku\|sonnet\|opus | -- | -- |
| `color` | required :: blue\|green\|yellow\|red\|purple\|cyan | -- | -- |
| `memory` | always `project` | -- | -- |
| `skills` | required, list of skill names | -- | -- |

## Naming Conventions

| What | Convention | Example |
|------|-----------|---------|
| Components | kebab-case | `go-dev-gocli`, `pm-gocli` |
| Fields | snake_case | `prd_document`, `build_result` |
| Display names | Title Case | "Go Backend Developer Agent" |
| Files | kebab-case.md | `go-dev-gocli.md` |
| Directories | kebab-case/ | `go-backend-gocli/` |

## Data Types

`string`, `bool`, `int`, `list[string]`, `list[object]`, `file_path`, `file_manifest`, `percentage`, `count`, `enum(...)`

## ON_FAIL Actions

`FAIL("message")`, `RETRY(N, fallback)`, `ESCALATE`, `SKIP`, `WARN`, `CONTINUE`

## Detail Levels (for HANDOFF / context_contracts)

`full`, `summary`, `sections[a, b, c]`, `file_manifest`, `omit`
