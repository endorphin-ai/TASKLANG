# Workflow: Write Workflow Pipeline

Use this playbook when creating a workflow YAML pipeline definition and its el-capitan orchestrator command.

## Guard

- Squad agents are defined (know which agents exist and their roles)
- Phase dependencies are understood (which agent needs output from which)
- Each agent has a skill with FORMAT.md (el-capitan parses structured output)

## Steps

1. **Read PIPELINE_TEMPLATE.md** — Read `.claude/workflows/PIPELINE_TEMPLATE.md` to get the canonical YAML structure. Also read `.claude/commands/EL_CAPITAN_TEMPLATE.md` for the orchestrator command structure.

2. **Scan existing agents and skills** — Read `.claude/agents/*.md` to catalog available agents (name, model, skill, modes). Read each agent's skill FORMAT.md to understand what output each agent produces.

3. **Design the phase graph** — Map requirements to phases:
   - Phase 0 is ALWAYS a PM agent (produces PRD) — mandatory
   - Order subsequent phases by data dependency (architect before dev, dev before tester)
   - Identify which outputs feed which inputs
   - Draw the dependency graph: `depends_on` for each phase
   - One-time setup operations (scaffolding, init) are standalone commands, NOT phases

4. **Write the workflow YAML** — Create `.claude/workflows/{squad-name}.yaml`:
   - `workflow_definition:` with name, description, version
   - `phases:` — for each phase: name, agent, mode (optional), description, input (list of context fields), output (list of context fields), validation (gate condition string), depends_on (list of phase names)
   - `error_handling:` — retry_count (2), on_failure (escalate_to_user), on_gate_failure (report_and_ask)
   - `context_schema:` — typed field definitions (field_name: "type — description")
   - `context_contracts:` — per output field: max_lines, producer phase, consumers map with detail_level (full|summary|sections[...]|file_manifest|omit)

5. **Design context contracts** — For each output field:
   - Who produces it? (single producer phase)
   - Who consumes it? (list consumer phases)
   - What detail level does each consumer need? (full for the immediate next phase, sections[...] for specific sections, file_manifest for just paths, omit for irrelevant)
   - What's the max_lines? (keep within 200 lines per field to prevent context snowball)

6. **Write the el-capitan command** — Create `.claude/commands/el-capitan.md` (or squad-specific name) following EL_CAPITAN_TEMPLATE:
   - IDENTITY as pipeline orchestrator
   - Parse `$ARGUMENTS` + detect `--dry-run`, `--interactive` flags
   - Load workflow YAML path
   - FOREACH phase: TaskCreate tracking + Task dispatch + VALIDATE gate + STORE output
   - Context handoff protocol referencing context_contracts
   - Typed context fields table
   - Final pipeline report template
   - Critical Rules: NEVER read worker .md files, NEVER do workers' jobs, ALWAYS dispatch via Task tool

7. **Write invoke-el-capitan** — Create the worker delegation endpoint command if it doesn't exist. Workers reference this in their final task.

8. **Verify pipeline integrity** — Check:
   - [ ] Phase 0 is PM agent
   - [ ] No circular dependencies in depends_on
   - [ ] Every phase.agent matches an existing agent's frontmatter name
   - [ ] Every input field is produced by an upstream phase's output
   - [ ] context_contracts cover all output fields with consumers
   - [ ] No phase exceeds 1500-line estimated context budget
   - [ ] El-capitan command has concrete Task() dispatch syntax
   - [ ] El-capitan NEVER rules include: read worker .md, do workers' jobs, skip gates

## Checklist
- [ ] Phase 0 is PM agent (mandatory)
- [ ] No one-time setup as pipeline phases (commands instead)
- [ ] Every phase has validation gate
- [ ] context_schema defines all typed fields
- [ ] context_contracts prevent context snowball (max_lines + detail_levels)
- [ ] El-capitan uses Task(subagent_type=...) dispatch pattern
- [ ] El-capitan has NEVER rules preventing it from doing workers' jobs
- [ ] Pipeline report template shows per-phase status
- [ ] Output matches FORMAT.md
