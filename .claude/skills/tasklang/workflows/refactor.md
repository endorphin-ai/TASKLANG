# Workflow: Refactor TaskLang Components

Use this playbook when improving existing TaskLang components — splitting god agents, merging overlapping skills, enriching thin workflows, standardizing structure.

## Guard

- Target components exist and have been reviewed (run review workflow first)
- Issues or improvement areas identified

## Steps

1. **Read current components** — Read all files involved in the refactor. Understand the current structure, dependencies, and cross-references.

2. **Categorize the refactor** — Determine what type of improvement:
   - **Split** — a god agent needs decomposition into focused agents
   - **Merge** — overlapping agents/skills should be consolidated
   - **Enrich** — thin skill needs deeper workflows, patterns, references
   - **Standardize** — components deviate from templates, need alignment
   - **Upgrade** — components use outdated patterns, need new structure

3. **Plan changes** — For each component affected:
   - What blocks will change?
   - What new files need creation? (e.g., new workflows for enriched skill)
   - What cross-references will break and need updating?
   - What agents bind to affected skills? (they need KNOWLEDGE path updates)

4. **Execute the refactor** — Apply changes following the relevant write-* workflow for each component created/modified:
   - **Split agent:** Create new agents via write-agent workflow. Create new skills via write-skill workflow. Update pipeline YAML phases. Update el-capitan dispatch.
   - **Merge:** Combine knowledge into surviving skill's SKILL.md. Redirect skill bindings. Remove deprecated component. Update pipeline.
   - **Enrich:** Add missing workflow playbooks. Fill in patterns/conventions from workflow analysis. Seed references/. Remove TODOs.
   - **Standardize:** Re-read templates. Rewrite to match current template structure. Preserve domain content while fixing structure.

5. **Update cross-references** — After structural changes:
   - Pipeline YAML phase agents match new agent names
   - El-capitan dispatch references are correct
   - Agent skills: fields point to correct (possibly renamed) skills
   - Agent KNOWLEDGE paths resolve
   - Workflow MAP in SKILL.md matches actual workflows/ contents

6. **Verify no regressions** — Run the review workflow against all changed components. Confirm:
   - [ ] No broken cross-references
   - [ ] No orphaned files (components referenced by nothing)
   - [ ] No structural regressions (lost sections, broken checklist items)
   - [ ] Pipeline still has valid dependency graph
   - [ ] Zero TODOs introduced

7. **Produce refactor report** — Show before/after structure, list of changes, verification results.

## Checklist
- [ ] Current state fully understood before changes
- [ ] Refactor type identified and plan documented
- [ ] All affected cross-references updated
- [ ] No orphaned components after refactor
- [ ] Review workflow passed on all changed components
- [ ] Pipeline integrity verified (if pipeline affected)
- [ ] Output matches FORMAT.md
