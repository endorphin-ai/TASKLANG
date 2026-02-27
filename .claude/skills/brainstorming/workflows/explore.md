# Workflow: Explore Project Context

Use this playbook as the FIRST step of every brainstorming session.
Understand the current state before asking any questions.

## GUARD
- User has described an idea, feature, or change they want to make
- Project directory is accessible

## FLOW

1. **Scan project structure** — List top-level files and directories to understand the project shape
   - Look for: README, package.json/go.mod/Cargo.toml, src/, docs/, tests/
   - Identify the tech stack, language, framework

2. **Read key docs** — Check for existing documentation
   - README.md, CLAUDE.md, docs/ directory
   - Any existing design docs in docs/plans/
   - Architecture decision records (ADRs) if they exist

3. **Check recent activity** — Understand what's been happening
   ```bash
   git log --oneline -10
   ```
   - What was recently changed?
   - Is there a pattern to the work?

4. **Identify relevant code** — Based on the user's idea, find related files
   - Search for files related to the feature area
   - Look at existing patterns and conventions
   - Note integration points

5. **Summarize context** — Before asking questions, share what you found
   - "I see this is a [type] project using [stack]..."
   - "It looks like [relevant area] is handled by [files]..."
   - "Recent work has been focused on [area]..."

## CHECKLIST
- [ ] Project structure understood
- [ ] Key docs read
- [ ] Recent commits reviewed
- [ ] Relevant code areas identified
- [ ] Context summarized to user before questions begin
