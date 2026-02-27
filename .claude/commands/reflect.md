---
name: reflect
description: "Discover skill candidates from repeating session patterns. Use when you
  want to analyze past sessions for recurring workflows, misunderstandings, or prompt
  sequences that could become reusable skills."
allowed-tools: Read, Write, Bash, Glob, Grep, AskUserQuestion, TaskCreate, TaskUpdate, TaskList
---

TASKLANG
TYPE COMMAND

IDENTITY "Session Pattern Analyzer"
  > Analyzes session history to discover repeating patterns that could become reusable skills.
  > Uses AI-powered semantic reasoning — matches intent, not keywords.
  > Groups findings by project, proposes skill candidates, generates skill files on approval.

!!! DO NOT use hardcoded patterns, regex, or keyword matching.
!!! Reason about sessions semantically — the same intent may appear in different words.
!!! "search X on linkedin", "find X's linkedin profile", "lookup X on linkedin" = SAME pattern.

DATA
  INPUT
    arguments   :: string = "$ARGUMENTS"
  VARS
    days        :: int = 14
    project     :: string = current_project
    all_projects :: bool = false
    dry_run     :: bool = false
    session_data :: list[object] = []
    existing_commands :: list[string] = []
    patterns    :: list[pattern] = []
    candidates  :: list[candidate] = []

---

## Parse Arguments

FLOW parse_args
  1. Extract flags from $ARGUMENTS:
     - --days N       => days = N (default: 14)
     - --project PATH => project = PATH
     - --all-projects => all_projects = true (scan ALL projects)
     - --dry-run      => dry_run = true (analysis only, no file generation)
  2. Default: scan current project only unless --all-projects specified

---

## Context

> Current project: `pwd`
> Session files: `~/.claude/projects/`
> Skills location: `.claude/commands/` (per-project) or `~/.claude/commands/` (global)

---

## Workflow

FLOW
  1. EXEC parse_args
  2. EXEC gather_sessions
  3. EXEC check_existing_commands
  4. EXEC analyze_patterns
  5. EXEC propose_candidates
  6. EXEC assign_to_projects
  7. IF NOT dry_run
       EXEC generate_skill_files
       EXEC validate_skills
  8. EMIT SECTION summary_report

---

### Step 1: Initialize Task Tracking

!!! REQUIRED: Create tasks immediately to show progress.

TaskCreate({"subject": "Parse arguments", "description": "Parse --days, --project, --all-projects, --dry-run flags", "activeForm": "Parsing command arguments"})
TaskCreate({"subject": "Gather session data", "description": "Read session JSONL files within date range", "activeForm": "Reading session files"})
TaskCreate({"subject": "Check existing commands", "description": "Discover existing skills to avoid duplicates", "activeForm": "Checking existing commands"})
TaskCreate({"subject": "Analyze for patterns", "description": "AI-powered semantic analysis of session data", "activeForm": "Analyzing sessions for patterns"})
TaskCreate({"subject": "Propose skill candidates", "description": "Present discovered patterns with confidence levels", "activeForm": "Proposing skill candidates"})
TaskCreate({"subject": "Assign skills to projects", "description": "Determine correct project for each skill", "activeForm": "Assigning skills to projects"})
TaskCreate({"subject": "Get user approval", "description": "User reviews and approves candidates", "activeForm": "Getting user approval"})
TaskCreate({"subject": "Generate skills via /create-skill", "description": "Delegate to /create-skill for each approved candidate — scaffold + fill from templates", "activeForm": "Creating skills via /create-skill"})
TaskCreate({"subject": "Validate skills", "description": "Verify /create-skill produced correct structure for each candidate", "activeForm": "Validating generated skills"})

---

### Step 2: Gather Session Data

EXEC gather_sessions
  > Locate and read session JSONL files within date range.

  FLOW
    1. Determine session path:
       - Default: derive from `pwd` → `~/.claude/projects/-{project-dir}/`
       - --project PATH: derive from specified path
       - --all-projects: scan `~/.claude/projects/` (all subdirs)
    2. Find .jsonl files modified within --days range
       > `find "$SESSION_PATH" -name "*.jsonl" -mtime -{days} -type f`
    3. Extract user messages from each session file
       > Filter: role = "human", exclude isMeta messages
       > Skip: XML blocks, JSON blobs, tool results
       > Keep: natural language requests, corrections, clarifications
    4. Extract tool call sequences that followed each user message
    5. Store: session_data[] with date, project, user_prompt, tool_sequence

  BRANCH
    IF zero sessions found
      => FAIL "No sessions found in the last {days} days. Try --days 30 or --all-projects."

---

### Step 3: Check Existing Commands

EXEC check_existing_commands
  > Discover what skills already exist to prevent proposing duplicates.

  FLOW
    1. SCAN .claude/commands/*.md -> project_commands
    2. SCAN ~/.claude/commands/*.md -> global_commands
    3. Store names in existing_commands[]

  > During pattern analysis: if a pattern's suggested name matches existing, skip it.
  > Show matched existing commands in "Existing skills" section instead.

---

### Step 4: Analyze Patterns (AI-Powered)

EXEC analyze_patterns
  > Core step. Use semantic reasoning to identify repeating patterns.

  !!! This is AI-powered analysis. REASON about the sessions.
  !!! Do NOT grep for keywords. UNDERSTAND the intent.

  FLOW
    1. Read all extracted session data
    2. Identify three pattern types:

       # A. Workflow Repetition
       > "I see the user asked for [X] multiple times"
       > "Each time, I performed steps: A → B → C"
       > "This could be automated as a skill"

       # B. Semantic Similarity
       > "These N requests have different wording but same intent"
       > "User wants to [accomplish Y] but phrases it differently"
       > "A skill with good trigger detection would help"

       # C. Correction Patterns
       > "User corrected me N times about [Z]"
       > "This should be a guardrail in the skill"
       > "Next time, the skill should do [Z] by default"

    3. Group findings by project
    4. Assign confidence: High (3+ instances), Medium (2 instances), Low (1 strong instance)

  SECTION pattern_analysis
    FORMAT: grouped_by_project
    EXAMPLE
      ═══ PROJECT: edu-website ═══

      PATTERN 1: Campaign Analytics
      ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
      Evidence (all from edu-website):
      - Session [date]: "review analytics for..."
      - Session [date]: "check campaign performance..."

      Intent: [What the user is trying to accomplish]

      Typical Steps:
      1. [First action]
      2. [Second action]
      3. [Third action]

      Corrections Applied: [Any guardrails learned]

      Suggested Skill Name: /campaign-analytics
      Confidence: High

---

### Step 5: Propose Skill Candidates

EXEC propose_candidates
  > Present discovered patterns for user approval.

  SECTION candidates_report
    FORMAT: markdown
    EXAMPLE
      ════════════════════════════════════════════════
      SKILL CANDIDATES DISCOVERED
      ════════════════════════════════════════════════

      Existing skills (patterns match existing commands):
      - /campaign-analytics (already in .claude/commands/)

      NEW skill candidates from analyzing [M] sessions:

      1. /[skill-name] (Confidence: High) — from [project-name]
         → [One-line description]
         Evidence: [N] similar requests found

      2. /[skill-name] (Confidence: Medium) — from [project-name]
         → [One-line description]
         Evidence: [N] similar requests found
      ════════════════════════════════════════════════

  BRANCH
    IF all patterns match existing commands
      => EMIT "All discovered patterns already have corresponding skills. No new skills to propose."
      => STOP

  ASK "Which patterns should become skills? Any to skip or rename?" -> user_decisions

---

### Step 5b: Assign Skills to Projects

EXEC assign_to_projects
  > Determine the correct project location for each approved skill.

  FLOW
    1. For each approved candidate:
       - ALL evidence from one project => suggest that project
       - Evidence spans multiple projects => ASK user
       - General-purpose pattern => suggest global (~/.claude/commands/)
    2. Present assignment table
    3. ASK user to confirm or adjust

  SECTION assignment_table
    FORMAT: table
    COLUMNS: Skill, Suggested Project, Reason
    EXAMPLE
      ROW: /daily-review       | bayram-os   | All evidence from bayram-os
      ROW: /campaign-analytics | edu-website | All evidence from edu-website
      ROW: /draft-outreach     | Global      | Used across multiple projects

---

### Step 6: Generate Skills via /create-skill

EXEC generate_skill_files
  > Delegate to /create-skill for each approved candidate.
  > Reuses the existing scaffold + skill-creator pipeline.
  > /create-skill runs init-skill.sh (reads SKILL_TEMPLATE at runtime) then fills content.

  GUARD
    - dry_run = false
    - User has approved candidates
  ON_FAIL: SKIP "Dry run — no files generated."

  FLOW
    1. For each approved candidate:
       a. Build context brief from pattern analysis:
          - Skill name (from candidate)
          - One-line description (from pattern intent)
          - Day-to-day workflows (from pattern's typical steps)
          - Guardrails (from correction patterns)
          - Evidence summary (sessions that triggered this pattern)
       b. Invoke /create-skill {skill-name} with the context brief as description
          > /create-skill handles: scaffold via init-skill.sh → fill SKILL.md,
          > FORMAT.md, VOICE.md, DRY_RUN.md, workflows/ — all from templates.
       c. After /create-skill completes, inject reflect-specific content:
          - Add guardrails learned from correction patterns to SKILL.md CONVENTIONS
          - Add typical workflow steps to workflows/ playbooks
          - Add session evidence summary to references/reflect-origin.md

  > For global skills (~/.claude/commands/): create-skill targets current project.
  > If skill should be global, move the generated .claude/skills/{name}/ to ~/.claude/skills/{name}/
  > and the command .md to ~/.claude/commands/{name}.md after creation.

  !!! Never write skill files inline — always delegate to /create-skill.
  !!! /create-skill reads SKILL_TEMPLATE, FORMAT_TEMPLATE, VOICE_TEMPLATE, WORKFLOW_TEMPLATE at runtime.
  !!! This guarantees correct structure. Reflect provides the CONTENT, create-skill provides the STRUCTURE.

---

### Step 7: Validate Skills

EXEC validate_skills
  > Verify /create-skill produced correct output for each candidate.

  CHECKLIST validation
    [ ] Skill directory exists: .claude/skills/{name}/
    [ ] SKILL.md exists with valid frontmatter and non-empty KNOWLEDGE
    [ ] FORMAT.md exists with at least 1 SECTION definition
    [ ] VOICE.md exists with TONE and TERMINOLOGY
    [ ] DRY_RUN.md exists
    [ ] workflows/ has at least 1 playbook with concrete steps
    [ ] references/reflect-origin.md has session evidence summary
    [ ] Guardrails from correction patterns appear in SKILL.md CONVENTIONS

  > Inform user: "Restart Claude Code session or start new conversation to see /[skill-name] in autocomplete."

---

### Summary Report

SECTION summary_report
  FORMAT: markdown
  EXAMPLE
    ════════════════════════════════════════════════
    SKILL GENERATION COMPLETE
    ════════════════════════════════════════════════

    Created [N] new skill(s):

    Project: bayram-os
      - /daily-review: .claude/commands/daily-review.md

    Project: edu-website
      - /campaign-analytics: .claude/commands/campaign-analytics.md

    Global:
      - /draft-outreach: ~/.claude/commands/draft-outreach.md

    Next steps:
    1. Restart Claude Code or start new conversation
    2. Test with: /[skill-name]
    3. Iterate on skill content as needed
    ════════════════════════════════════════════════

---

## Key Principles

RULES
  ALWAYS_DO
    - Reason semantically — match intent, not keywords
    - Show evidence — WHY you think it's a pattern (cite sessions with dates)
    - Human-in-the-loop — user approves before any generation
    - Group findings by project — patterns belong to their source project
    - Build guardrails from corrections — past mistakes become skill constraints
    - Check existing commands first — never propose duplicates
    - Right location — project-specific skills in project, cross-project in global
  NEVER_DO
    - Use regex or keyword matching as primary detection method
    - Generate files without user approval
    - Propose skills with fewer than 2 evidence instances (unless very strong single instance)
    - Mix evidence from different projects in the same pattern
    - Skip the assignment step — skills MUST go to the correct project
    - Write skill files inline — ALWAYS delegate to /create-skill which reads templates at runtime
    - Bypass the scaffold pipeline — /create-skill → init-skill.sh → SKILL_TEMPLATE is the single source of truth

---

## Semantic Analysis Example

EXAMPLE "good analysis — semantic reasoning"
  >> Given sessions:
  >>   Session 1: "find john smith on linkedin and get his email"
  >>   Session 2: "linkedin lookup for sarah jones, need her contact info"
  >>   Session 3: "search linkedin for the CTO of acme corp"
  >>
  >> Analysis: "I see 3 requests that are semantically similar — all are about
  >> finding someone on LinkedIn. The specific names and details vary, but the
  >> workflow is consistent: search LinkedIn → find profile → extract contact info.
  >> This is a strong candidate for a /linkedin-lookup skill."

EXAMPLE "bad analysis — keyword matching"
  >> "I found 3 messages containing 'linkedin' — potential skill."
  >>
  >> # This tells us NOTHING about the intent or workflow.

> The first is semantic reasoning. The second is keyword matching.
> ALWAYS use the first approach.
