# Workflow: Write Slash Command

Use this playbook when creating a new `.claude/commands/*.md` command in TaskLang.

## Guard

- Command purpose is defined (what it does, who invokes it)
- Command name follows kebab-case convention
- No existing command with the same name

## Steps

1. **Read COMMAND_TEMPLATE.md** — Read `.claude/commands/COMMAND_TEMPLATE.md` to get the canonical command skeleton. Follow this structure exactly.

2. **Scan existing commands** — Read `.claude/commands/*.md` to understand naming patterns, argument handling, and dispatch patterns. Identify if this command overlaps with an existing one.

3. **Determine command type** — Is this a:
   - **Dispatcher command** — dispatches a single agent via Task tool (like `/fix`, `/test`)
   - **Orchestrator command** — dispatches multiple agents in sequence (like `/el-capitan`)
   - **Utility command** — performs operations directly without dispatching agents (like `/generate-claude-md`)
   - **Entry point command** — routes to a complex system prompt (like `/architect`)

4. **Write YAML frontmatter** — Set:
   - `name:` — kebab-case, becomes the `/name` invocation
   - `description:` — one-line purpose

5. **Write IDENTITY** — One sentence stating what this command accomplishes and why it exists.

6. **Write DATA INPUT** — Always start with `arguments :: string = "$ARGUMENTS"`. Parse expected arguments with type annotations. Add BRANCH for missing required arguments with ASK prompt.

7. **Write FLOW** — Numbered steps. For dispatcher commands:
   - Parse input and detect flags
   - Build the worker prompt (include mode directive, context, dry-run flag)
   - `Task(subagent_type="{agent}", prompt="...", description="...")` — concrete dispatch
   - Collect worker output
   - Present results to user
   For utility commands: direct action steps.

8. **Write SECTION output** — Define what the command produces. Include a concrete report template with placeholders the command fills at runtime.

9. **Write EXAMPLE blocks** — At least 2 examples showing different usage patterns (basic, with flags, edge case). Each with INPUT and EXPECTED output.

10. **Write Edge Cases** — BRANCH block handling: missing arguments, wrong targets, redirect to better commands, empty results.

11. **Verify structure** — Check:
    - [ ] Frontmatter has name and description
    - [ ] IDENTITY present
    - [ ] `$ARGUMENTS` captured in DATA INPUT
    - [ ] FLOW has numbered concrete steps
    - [ ] Dispatcher commands use `Task(subagent_type=...)` syntax
    - [ ] At least 2 EXAMPLE blocks
    - [ ] Edge cases handle common misuse

## Checklist
- [ ] Follows COMMAND_TEMPLATE structure exactly
- [ ] `$ARGUMENTS` is the entry point for user input
- [ ] Dispatcher commands reference agents by their frontmatter `name`
- [ ] Task dispatch includes subagent_type, prompt, and description
- [ ] At least 2 usage examples with different scenarios
- [ ] Edge cases redirect misuse to correct commands
- [ ] Critical Rules section with NEVER/ALWAYS constraints
- [ ] Output matches FORMAT.md
