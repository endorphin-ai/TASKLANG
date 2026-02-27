# Workflow: Write Design Doc and Transition

Use this playbook after the user has approved the complete design.
Write the design doc, commit it, and hand off to writing-plans.

## GUARD
- Design has been presented and approved by the user
- All sections reviewed and validated
- User has given final "go ahead"

## FLOW

1. **Create docs/plans/ directory** (if it doesn't exist)
   ```bash
   mkdir -p docs/plans
   ```

2. **Write design document** — Save to `docs/plans/YYYY-MM-DD-<topic>-design.md`

   Structure:
   ```markdown
   # Design: <Topic>
   *Date: YYYY-MM-DD*
   *Status: Approved*

   ## Overview
   [1-3 sentences: what we're building and why]

   ## Approaches Considered
   [List of approaches with trade-offs, mark the chosen one]

   ## Architecture
   [Architecture decisions and component structure]

   ## Components
   [What each piece does, interfaces between them]

   ## Data Flow
   [How data moves through the system]

   ## Error Handling
   [Failure modes and recovery strategies]

   ## Testing Strategy
   [What to test, how to test it]

   ## Open Questions
   [Anything still uncertain]
   ```

3. **Commit the design doc**
   ```bash
   git add docs/plans/YYYY-MM-DD-<topic>-design.md
   git commit -m "docs: add design for <topic>"
   ```

4. **Transition to writing-plans** — Invoke the writing-plans skill
   > "Design approved and documented. Now creating the implementation plan..."
   - Pass the design doc path as context
   - The writing-plans skill takes over from here

## CHECKLIST
- [ ] Design doc written to docs/plans/YYYY-MM-DD-<topic>-design.md
- [ ] All approved sections included
- [ ] Design doc committed to git
- [ ] writing-plans skill invoked as the next step
- [ ] NO implementation skills invoked (only writing-plans)
