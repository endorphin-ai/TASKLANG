# Workflow: Review TaskLang Components

Use this playbook when reviewing existing TaskLang components (agents, skills, commands, pipelines) for correctness, completeness, and anti-patterns.

## Guard

- Component files exist and are readable
- Component type is known (agent, skill, command, pipeline)

## Steps

1. **Identify components to review** — Read the target files. Determine the TYPE of each component from its location and content.

2. **Check frontmatter** — Verify YAML frontmatter has all required fields for the component type:
   - AGENT: name, description (with routing examples), model, color, memory, skills (MANDATORY)
   - SKILL: name, description
   - COMMAND: name, description
   - Verify field values are valid (model is haiku|sonnet|opus, color is one of 6 allowed)

3. **Check structural completeness** — For each component type, verify required blocks:
   - AGENT: IDENTITY, DETECT, at least 1 MODE (each with WORKFLOW + TASKS REQUIRED), KNOWLEDGE ref, MEMORY, FLOW, QUALITY, RULES (ALWAYS_DO + NEVER_DO), footer
   - SKILL: KNOWLEDGE (PATTERNS, CONVENTIONS, STRATEGY), REQUIRE list, companion files exist
   - FORMAT: SECTION blocks (each with FORMAT type), at least one EXAMPLE
   - VOICE: TONE, REPORTING, TAGS, TERMINOLOGY
   - COMMAND: IDENTITY, DATA INPUT with $ARGUMENTS, FLOW, SECTION output, at least 1 EXAMPLE
   - WORKFLOW: GUARD, FLOW with 4+ steps, CHECKLIST

4. **Check cross-references** — Verify all references resolve:
   - Agent `skills:` field points to existing skill directory
   - Agent MODE WORKFLOW references exist in the skill's workflows/
   - Agent KNOWLEDGE paths exist
   - Command Task dispatches reference agents by correct frontmatter `name`
   - Pipeline phase agents exist

5. **Check for anti-patterns** — Scan for known problems:
   - [STRUCT] Missing required sections
   - [SYNTAX] Mixed YAML/TaskLang, wrong keyword case, bad indentation
   - [ABSTRACT] Workflow steps with placeholders ("{Do the work}", "Gather context")
   - [ORPHAN] References to nonexistent components
   - [TODO] Unresolved TODO placeholders in completed components
   - [SCOPE] Files in wrong location for type
   - [NAMING] Wrong case conventions (should be kebab-case components, snake_case fields)

6. **Check workflow quality** — For each workflow playbook:
   - Does each step answer: WHAT do I do? WITH WHAT tool? PRODUCING WHAT?
   - Could a new hire follow this on day one?
   - Are GUARD conditions real prerequisites (not placeholders)?
   - Does CHECKLIST have concrete verifications (not "Check quality")?

7. **Produce review report** — Per FORMAT.md: summary, components table, structure verification checklist, anti-pattern findings (tagged), quality checklist. Include concrete fix suggestions for every issue found.

## Checklist
- [ ] All components in scope reviewed
- [ ] Frontmatter fields verified for each type
- [ ] Structural completeness checked
- [ ] Cross-references resolved
- [ ] Anti-pattern scan completed
- [ ] Workflow quality assessed (concrete steps, not abstract)
- [ ] Every issue has a concrete fix suggestion
- [ ] Output matches FORMAT.md
