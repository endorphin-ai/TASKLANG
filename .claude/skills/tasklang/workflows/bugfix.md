# Workflow: Fix TaskLang Structural Issues

Use this playbook when fixing structural problems in existing TaskLang components — missing sections, broken references, anti-patterns, TODO placeholders.

## Guard

- Target component has been reviewed (issues identified)
- Issue type is known (structural, syntax, abstract, orphan, naming)

## Steps

1. **Read the component** — Read the full file. Identify the component type from location and content. Read its skill's companion files if it's an agent.

2. **Read the relevant template** — Load the canonical template for this component type:
   - Agent: `.claude/agents/AGENT_TEMPLATE.md`
   - Skill: `.claude/skills/SKILL_TEMPLATE.md`
   - Command: `.claude/commands/COMMAND_TEMPLATE.md`
   - Pipeline: `.claude/workflows/PIPELINE_TEMPLATE.md`
   - Format: `.claude/skills/FORMAT_TEMPLATE.md`
   - Voice: `.claude/skills/VOICE_TEMPLATE.md`
   - Workflow: `.claude/skills/WORKFLOW_TEMPLATE.md`

3. **Diagnose each issue** — For each reported problem:
   - **[STRUCT]** — compare against template to find missing blocks. Add them with correct structure.
   - **[SYNTAX]** — find incorrect keyword usage, mixed YAML/TaskLang, bad indentation. Fix syntax.
   - **[ABSTRACT]** — identify vague workflow steps. Rewrite with concrete action, tool, and output.
   - **[ORPHAN]** — trace the broken reference. Either create the missing target or remove the reference.
   - **[TODO]** — fill the placeholder with real domain content. If content unknown, flag for user.
   - **[NAMING]** — apply correct conventions (kebab-case components, snake_case fields).

4. **Apply fixes** — Edit the component files. For each fix:
   - Show what changed (before/after or added block)
   - Ensure fix doesn't break other cross-references
   - Maintain existing domain content — only fix structure, don't rewrite content

5. **Verify fix** — Re-run the structure verification checklist for the component type. Confirm:
   - [ ] Issue no longer present
   - [ ] No new issues introduced
   - [ ] Cross-references still resolve
   - [ ] Zero TODOs (unless intentionally deferred)

## Checklist
- [ ] Relevant template read for comparison
- [ ] Each issue diagnosed with root cause
- [ ] Fixes preserve existing domain content
- [ ] No new cross-reference breaks
- [ ] Structure verification passes after fix
- [ ] Output matches FORMAT.md
