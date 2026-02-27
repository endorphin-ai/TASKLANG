TASKLANG
TYPE FORMAT

> Output format for TaskLang authoring and review tasks.
> Agents producing TaskLang components MUST match this structure.

---

SECTION summary
  FORMAT: prose
  REQUIRED: true
  > 1-3 sentences: what component was created/reviewed, its type, and status.
  EXAMPLE
    >> Created `go-dev-gocli` agent definition (TYPE AGENT) with 2 operating modes,
    >> bound to skill `go-backend-gocli`. All required sections present, zero TODOs.

SECTION components
  FORMAT: table
  REQUIRED: true
  COLUMNS: File, Type, Purpose, Status
  > List every file created or modified.
  EXAMPLE
    ROW: .claude/agents/go-dev-gocli.md               | AGENT    | Backend developer agent         | created
    ROW: .claude/skills/go-backend-gocli/SKILL.md      | SKILL    | Core Go backend knowledge       | created
    ROW: .claude/skills/go-backend-gocli/FORMAT.md     | FORMAT   | Output format specification     | created
    ROW: .claude/skills/go-backend-gocli/VOICE.md      | VOICE    | Communication style             | created
    ROW: .claude/skills/go-backend-gocli/DRY_RUN.md    | DRYRUN   | Dry-run analysis behavior       | created
    ROW: .claude/skills/go-backend-gocli/workflows/feature.md | WORKFLOW | Feature implementation playbook | created

SECTION structure_verification
  FORMAT: checklist
  REQUIRED: true
  > Verify TaskLang structural correctness for each component created.
  EXAMPLE
    [x] YAML frontmatter has all required fields for component type
    [x] IDENTITY present and specific (not generic)
    [x] Every MODE has WORKFLOW reference and TASKS REQUIRED
    [x] DETECT block covers all modes + DEFAULT
    [x] KNOWLEDGE references existing skill files
    [x] RULES has ALWAYS_DO and NEVER_DO
    [x] Zero TODO placeholders remaining
    [x] All @references point to existing components
    [ ] Skill has all companion files (FORMAT.md, VOICE.md, DRY_RUN.md, workflows/)

SECTION anti_patterns
  FORMAT: list
  REQUIRED: false
  > Only include if anti-patterns were detected during review.
  EXAMPLE
    - [STRUCT] Missing DETECT block -- agent has 2 modes but no mode selection logic
    - [SCOPE] SCOPE.WRITE includes go.mod -- should be in DENY
    - [ABSTRACT] Workflow step 3 says "Execute" -- needs concrete action with tool and output
    - [ORPHAN] MODE review has no WORKFLOW reference -- add workflows/review.md
    - [TODO] 3 unresolved TODO placeholders in SKILL.md

SECTION quality_checklist
  FORMAT: checklist
  REQUIRED: true
  EXAMPLE
    [x] Component type matches file location
    [x] Frontmatter fields correct for type
    [x] No mixing of YAML and TaskLang syntax
    [x] UPPERCASE keywords only for block openers
    [x] Indentation consistent (2-space)
    [ ] Names follow conventions (kebab-case components, snake_case fields)

---

## Complete Output Example

EXAMPLE "agent creation output"
  >> ## Summary
  >> Created `go-dev-gocli` agent definition (TYPE AGENT) with default and fix modes,
  >> bound to skill `go-backend-gocli`. Structurally complete -- all required sections present.
  >>
  >> ## Components
  >> | File | Type | Purpose | Status |
  >> |------|------|---------|--------|
  >> | .claude/agents/go-dev-gocli.md | AGENT | Backend developer agent | created |
  >>
  >> ## Structure Verification
  >> - [x] YAML frontmatter: name, description, model, color, memory, skills
  >> - [x] IDENTITY present and role-specific
  >> - [x] MODE default: WORKFLOW feature.md, 3 TASKS REQUIRED
  >> - [x] MODE fix: WORKFLOW bugfix.md, 2 TASKS REQUIRED
  >> - [x] DETECT covers --fix and DEFAULT
  >> - [x] KNOWLEDGE references .claude/skills/go-backend-gocli/
  >> - [x] RULES: 5 ALWAYS_DO, 5 NEVER_DO
  >> - [x] Zero TODOs
  >>
  >> ## Quality Checklist
  >> - [x] TYPE AGENT matches .claude/agents/ location
  >> - [x] Frontmatter has model: opus, skills: [go-backend-gocli]
  >> - [x] No YAML/TaskLang mixing
  >> - [x] Keywords UPPERCASE, attributes indented
  >> - [x] kebab-case names, snake_case fields
