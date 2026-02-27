---
name: create-skill
description: "Create a new skill using scaffold + skill-creator guidance"
---

TASKLANG
TYPE COMMAND

IDENTITY "Skill Creator"
  > Scaffold a new skill directory and fill it with domain-specific content.

DATA
  INPUT
    arguments :: string = "$ARGUMENTS"
    # Expected: /create-skill [name] [description]
    name        :: string    # kebab-case (e.g., golang-dev, react-dev, qa-testing)
    description :: string    # optional, one-line purpose

BRANCH
  IF name is missing
    ASK "What should this skill be called? (kebab-case)" -> name

---

FLOW
  1. Scaffold -- create skill directory with all required files
  2. Fill -- write real domain-specific content into scaffolded files

---

EXEC scaffold
  > Run scaffold script to create full directory:
  $ bash .claude/scripts/init-skill.sh {name}

  > Creates:
  SCAFFOLD SKILL {name}
    .claude/skills/{name}/
      SKILL.md           TODO: core knowledge + domain patterns
      FORMAT.md          TODO: output format specification
      VOICE.md           TODO: communication style guide
      DRY_RUN.md         TODO: dry-run analysis instructions
      scripts/           # executable code
      references/        # patterns, examples, conventions
      workflows/
        feature.md       TODO: feature workflow
        bugfix.md        TODO: bugfix workflow
        review.md        TODO: review workflow

EXEC fill_content
  > Read .claude/skills/skill-creator/SKILL.md for guidance. Follow its process:

  FLOW
    1. Understand -- ask user what this skill does, triggers, concrete usage examples
    2. Plan -- identify scripts, references, domain knowledge to include
    3. Edit -- fill scaffolded files:
       - SKILL.md -- core patterns, conventions, domain expertise. Keep < 500 lines. Use references/ for detail.
       - FORMAT.md -- structured output agents must produce (sections, tables, checklists)
       - VOICE.md -- tone, terminology, issue flagging, report structure
       - DRY_RUN.md -- what analysis in dry-run, what plan output to produce
       - workflows/ -- step-by-step playbooks for feature, bugfix, review
       - references/ -- accumulated patterns, proven approaches, examples
    4. Iterate -- test skill on real tasks, refine

---

RULES
  ALWAYS_DO
    - description field in SKILL.md frontmatter is the primary trigger — be specific
    - Keep SKILL.md body under 500 lines — move detail to references/
    - Every agent using this skill expects FORMAT.md, VOICE.md, DRY_RUN.md, and workflows/ to exist
