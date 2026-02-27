# Dry-Run Behavior for TaskLang Authoring

When `--dry-run` is active, analyze and plan TaskLang components without creating files.

## What to Analyze

1. **Read requirements** — understand what component is needed (agent, skill, command, pipeline)
2. **Scan existing components** — read `.claude/agents/`, `.claude/skills/`, `.claude/commands/`, `.claude/workflows/` to understand current squad
3. **Check for conflicts** — does a component with this name already exist? Does a skill with overlapping purpose exist?
4. **Design the skeleton** — determine which blocks, modes, workflows are needed
5. **Map dependencies** — which skills, agents, commands does this component reference? Do they exist?
6. **Estimate scope** — how many files will be created, what's the total component count

## What to Output

For each planned component, produce:

- **File path** — where it will be created
- **Component type** — AGENT, SKILL, FORMAT, VOICE, DRYRUN, WORKFLOW, COMMAND, PIPELINE
- **Structure outline** — which blocks will be included (IDENTITY, DETECT, MODE names, KNOWLEDGE sections)
- **Key decisions** — model choice for agents, skill binding, mode design, workflow selection
- **Dependencies** — @references that must exist, skills that must be created first
- **Potential issues** — naming conflicts, missing prerequisites, structural risks

## What NOT to Do

- DO NOT create, modify, or delete any `.md` or `.yaml` files
- DO NOT run scaffold scripts (`init-skill.sh`, `init-agent.sh`)
- DO still read all existing components to inform the design
- DO still apply the full review checklist to catch structural issues in the plan
- DO produce the complete structure verification checklist (all should be `[ ]` not `[x]` since nothing was created)
