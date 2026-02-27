# Workflow: Write Project Rules

Use this playbook when creating `.claude/rules/*.md` files — modular project instructions in TaskLang.

## Guard

- Topic is defined (what convention, standard, or policy to codify)
- Files the rules apply to are known (glob pattern)

## Steps

1. **Scan existing rules** — Read `.claude/rules/*.md` to avoid duplicating or contradicting existing rules. Understand the granularity — each file is one topic.

2. **Define scope** — Determine `APPLIES_TO:` glob pattern (e.g., `internal/**/*.go`, `**/*_test.go`, `.claude/agents/*.md`). Rules only fire for matching files.

3. **Write the rules file** — Structure:
   - `TASKLANG` + `TYPE RULES` header
   - `TOPIC:` — human-readable topic name (e.g., "Go Error Handling")
   - `APPLIES_TO:` — glob pattern for target files
   - `CONVENTIONS` — numbered or bulleted list of rules
   - `CHECKLIST` — `[ ]` items for verification
   - `PRIORITY` (optional) — severity level for violations (critical, high, low)
   - `NEVER_DO` (optional) — hard constraints
   - `EXAMPLE` blocks — showing correct patterns with `>>` code snippets

4. **Verify quality** — Check:
   - [ ] TOPIC is specific (not "Coding Standards" — too broad)
   - [ ] APPLIES_TO glob matches the intended files
   - [ ] CONVENTIONS are actionable (not "write good code")
   - [ ] EXAMPLE shows concrete correct code, not abstract descriptions
   - [ ] No overlap with existing rules files

## Checklist
- [ ] TYPE RULES header present
- [ ] TOPIC is specific and descriptive
- [ ] APPLIES_TO glob is accurate
- [ ] Conventions are concrete and actionable
- [ ] At least one EXAMPLE with code
- [ ] No contradictions with existing rules
- [ ] Output matches FORMAT.md
