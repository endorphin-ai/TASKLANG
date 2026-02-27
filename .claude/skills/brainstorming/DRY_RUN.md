# Dry-Run Behavior

When `--dry-run` is active, run the full brainstorming exploration and propose a design
without writing the design doc or transitioning to implementation.

## What to Analyze
- Explore project context (files, docs, commits) — same as normal
- Identify the key questions that would need answering
- Propose 2-3 approaches with trade-offs
- Draft the design sections

## What to Output
- **Context summary**: What was discovered about the project
- **Key questions**: Questions that would be asked during clarification
- **Proposed approaches**: 2-3 approaches with trade-offs
- **Draft design**: Outline of what the design doc would contain
- **Estimated complexity**: Simple (1-page design) / Medium / Complex (multi-section)

## What NOT to Do
- DO NOT write the design doc to docs/plans/
- DO NOT commit anything to git
- DO NOT invoke writing-plans or any implementation skill
- DO still explore the codebase and propose real design options
