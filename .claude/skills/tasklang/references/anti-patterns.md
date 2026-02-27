# TaskLang Anti-Patterns

Known problems to check for when reviewing or writing TaskLang components.

## Agent Anti-Patterns

| # | Anti-Pattern | Symptom | Fix |
|---|---|---|---|
| 1 | **God Agent** | One agent tries to do everything | Decompose into focused agents with separate skills |
| 2 | **Orphan Agent** | No workflow connection, never dispatched | Integrate into pipeline or deprecate |
| 3 | **Skillless Agent** | No `skills:` field in frontmatter | Add skill binding — use `init-agent.sh` which enforces it |
| 4 | **Mode-Blind Tasks** | Multiple modes but single undifferentiated task list | Each MODE needs its own TASKS REQUIRED + WORKFLOW |
| 5 | **Missing Delegation** | Last task is NOT el-capitan delegation | Add DELEGATE /invoke-el-capitan as final task |
| 6 | **Vague Identity** | "Helps with coding" instead of specific role | Rewrite: role, scope (which dirs), relationship to other agents |

## Skill Anti-Patterns

| # | Anti-Pattern | Symptom | Fix |
|---|---|---|---|
| 7 | **Thin Skill** | Missing FORMAT.md, VOICE.md, DRY_RUN.md, or workflows/ | Use `init-skill.sh` which creates all companion files |
| 8 | **Abstract Patterns** | KNOWLEDGE patterns not traceable to any workflow | Delete unused patterns, derive from real workflow steps |
| 9 | **Empty References** | `references/` has no files | Seed with at least one example or pattern file |
| 10 | **Placeholder Workflows** | Steps say "{Gather context}", "{Execute}", "{Verify}" | Rewrite with concrete actions: what tool, which file, what output |

## Pipeline Anti-Patterns

| # | Anti-Pattern | Symptom | Fix |
|---|---|---|---|
| 11 | **Missing PM** | Dev agents without PRD | Add PM as Phase 0 — mandatory |
| 12 | **Setup-as-Workflow** | One-time ops (scaffolding) as pipeline phases | Make standalone commands instead |
| 13 | **Context Snowball** | Later phases get all upstream context | Add context_contracts with max_lines + detail_level |
| 14 | **Blind Handoff** | No context/format spec between agents | Add typed context_schema and context_contracts |
| 15 | **Missing Orchestrator** | 3+ pipeline agents without coordinator | Use /create-el-capitan |

## Command Anti-Patterns

| # | Anti-Pattern | Symptom | Fix |
|---|---|---|---|
| 16 | **Self-Doing Dispatcher** | Command dispatches agent but also does the work itself | Add NEVER rule: "Do workers' jobs yourself" |
| 17 | **No Examples** | Command has zero EXAMPLE blocks | Add at least 2 usage examples |
| 18 | **Missing Edge Cases** | No BRANCH for empty input, wrong target, misuse | Add edge case handling with redirects to correct commands |

## Structural Anti-Patterns

| # | Anti-Pattern | Symptom | Fix |
|---|---|---|---|
| 19 | **Copy-Paste Agents** | Nearly identical instructions | Extract shared knowledge into a skill |
| 20 | **Format Mismatch** | Agent A outputs markdown, B expects JSON | Standardize via FORMAT.md |
| 21 | **Stale Agent** | Not updated despite domain changes | Refresh against current templates |
| 22 | **TODO in Production** | TODO placeholders in supposedly complete components | Fill or remove every TODO |
