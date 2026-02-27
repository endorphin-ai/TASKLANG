# Workflow: Write Skill Playbook

Use this playbook when creating a new skill directory with all companion files.

## Guard

- Agent role and day-to-day tasks are defined (know what this person does before writing the skill)
- Skill name follows kebab-case convention
- The `.claude/skills/{name}/` directory does not already exist

## Steps

1. **Scaffold the directory** — Run `bash .claude/scripts/init-skill.sh {skill-name}` to create the full directory structure with placeholder files. This creates SKILL.md, FORMAT.md, VOICE.md, DRY_RUN.md, scripts/, references/, and workflows/ with starter playbooks.

2. **Map the role persona** — Before writing anything, answer: "If I hired this person, what would they do every day?" List 4-8 concrete daily tasks. Each task becomes a workflow file. This is the SOURCE OF TRUTH — everything else derives from this.

3. **Write SKILL.md** — Fill in the scaffolded SKILL.md:
   - `name:` and `description:` in frontmatter (trigger conditions, be specific)
   - **Purpose** — what this skill provides and who uses it
   - **Day-to-Day Workflows** — MAP of workflow files to real tasks (from step 2)
   - **Key Patterns** — concrete techniques the agent uses IN the workflows. Every pattern must be traceable to a workflow step. If a pattern isn't used in any workflow, delete it.
   - **Conventions** — rules enforced IN the workflows. Same traceability rule.
   - **Knowledge Strategy** — what patterns to capture in references/, update permissions

4. **Write FORMAT.md** — Define the structured output:
   - List every SECTION with FORMAT type (prose|table|list|checklist|code)
   - Add COLUMNS for table sections
   - Mark REQUIRED sections
   - Add EXAMPLE for each section showing realistic content
   - Add one complete "gold standard" output example at the bottom
   - This is what el-capitan parses — deviations break the pipeline

5. **Write VOICE.md** — Define communication style:
   - TONE — technical level, formality, verbosity
   - REPORTING — structure of status updates (what comes first)
   - TAGS — domain-specific severity/category markers with `[TAG] = description`
   - TERMINOLOGY — USE/NOT pairs for consistent vocabulary

6. **Write DRY_RUN.md** — Define dry-run analysis behavior:
   - What real analysis to perform (same as normal)
   - What to output (plans, file paths, decisions — not actual files)
   - What NOT to do (no file creation, no artifact builds)

7. **Write workflow playbooks** — For each daily task from step 2, create `workflows/{task}.md`:
   - GUARD — real prerequisites (not placeholders)
   - FLOW — concrete numbered steps answering: WHAT do I do? WITH WHAT tool/file? PRODUCING WHAT result?
   - CHECKLIST — concrete verifications
   - DELEGATE — hand back to el-capitan
   - Test: could a new hire follow this on day one? If not, it's too abstract.

8. **Seed references/** — Add at least one reference file with real patterns or examples the agent will use. Empty references/ means the agent starts every session cold.

9. **Verify completeness** — Check:
   - [ ] SKILL.md has zero TODOs
   - [ ] FORMAT.md has EXAMPLE for every SECTION
   - [ ] VOICE.md has TAGS and TERMINOLOGY
   - [ ] DRY_RUN.md has domain-specific (not generic) instructions
   - [ ] Every workflow in SKILL.md MAP exists as a file in workflows/
   - [ ] Every workflow has GUARD, FLOW with 4+ concrete steps, CHECKLIST
   - [ ] references/ has at least one seed file

## Checklist
- [ ] Scaffold script created directory structure
- [ ] Role persona mapped — daily tasks listed before writing
- [ ] SKILL.md patterns traceable to workflows (no abstract patterns)
- [ ] FORMAT.md has complete output example
- [ ] VOICE.md has TAGS and TERMINOLOGY defined
- [ ] Every workflow playbook has concrete steps (not placeholders)
- [ ] references/ seeded with at least one file
- [ ] Zero TODO placeholders across all files
- [ ] Output matches FORMAT.md
