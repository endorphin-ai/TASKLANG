# Workflow: Write Agent Definition

Use this playbook when creating a new agent `.md` file in TaskLang.

## Guard

- Agent role and purpose are defined (from user request or squad design schema)
- A skill exists (or will be created) for the agent to bind to
- Agent name follows kebab-case convention

## Steps

1. **Read AGENT_TEMPLATE.md** — Read `.claude/agents/AGENT_TEMPLATE.md` to get the canonical agent skeleton. Every agent MUST follow this structure. Do not invent your own.

2. **Read the target skill** — Read the skill's SKILL.md, FORMAT.md, VOICE.md to understand what knowledge this agent will have. Read `workflows/` to know which playbooks are available for MODE references.

3. **Scan existing agents** — Read `.claude/agents/*.md` to understand naming patterns, model allocation, and how existing agents structure their modes and tasks. Avoid duplicating an existing agent's scope.

4. **Write YAML frontmatter** — Set all required fields:
   - `name:` — kebab-case, becomes the Task tool dispatch key (`subagent_type` value)
   - `description:` — include "Use when:" conditions and "Examples:" with User/Assistant pairs for routing
   - `model:` — haiku (simple), sonnet (moderate), opus (complex reasoning)
   - `color:` — pick unused color from blue|green|yellow|red|purple|cyan
   - `memory: project`
   - `skills:` — list with at least one skill name (MANDATORY)

5. **Write IDENTITY** — 2-3 sentences. State the role, the domain scope (which directories/packages), and the relationship to other agents. Be specific — "Writes production Go code across all backend packages" not "Helps with coding."

6. **Write DETECT and MODEs** — Define `DETECT mode FROM arguments` with flag-to-mode mapping + DEFAULT. For each MODE:
   - `TRIGGER:` — what activates it (flag or default)
   - `WORKFLOW:` — path to the playbook file in the skill's `workflows/` directory
   - `TASKS REQUIRED` — concrete task list with `DOING:` active form for each
   - `TASKS OPTIONAL WHEN` — conditional tasks (e.g., `dry_run`)
   - Each MODE must have at least 1 REQUIRED task
   - Last task is ALWAYS delegation: "Delegate to el-capitan via /invoke-el-capitan"

7. **Write KNOWLEDGE reference** — List the exact skill files to read on every invocation:
   ```
   Read: .claude/skills/{skill}/SKILL.md
   Read: .claude/skills/{skill}/FORMAT.md
   Read: .claude/skills/{skill}/VOICE.md
   Read: .claude/skills/{skill}/DRY_RUN.md
   Scan: .claude/skills/{skill}/workflows/
   Scan: .claude/skills/{skill}/references/
   ```

8. **Write remaining sections** — Knowledge Management (proactive vs ask-first updates), Persistent Memory (path, guidelines), Dry-Run Detection, Task Tracking (with concrete TaskCreate JSON examples), Instructions (7-step flow), Quality Standards checklist, Critical Behavioral Rules (ALWAYS/NEVER), footer metadata block.

9. **Verify structure** — Run the structure verification checklist:
   - [ ] Frontmatter has all required fields for TYPE AGENT
   - [ ] IDENTITY is specific, not generic
   - [ ] Every MODE has WORKFLOW + TASKS REQUIRED
   - [ ] DETECT covers all modes + DEFAULT
   - [ ] KNOWLEDGE references real skill files
   - [ ] RULES has ALWAYS_DO and NEVER_DO
   - [ ] Task Tracking includes delegation as last task
   - [ ] Zero TODO placeholders
   - [ ] All `@references` point to existing components

## Checklist
- [ ] Agent created via scaffold script or follows AGENT_TEMPLATE exactly
- [ ] skills: field present and references existing skill
- [ ] Every MODE has a WORKFLOW reference to a real playbook
- [ ] DETECT block handles all modes including DEFAULT
- [ ] Last task in Task Tracking is el-capitan delegation
- [ ] Description has routing examples (Use when + Examples)
- [ ] Output matches FORMAT.md
