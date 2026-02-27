# Workflow: Design Presentation and Approval

Use this playbook to propose approaches, present the design, and get user approval.

## GUARD
- Context explored (explore.md completed)
- Clarifying questions answered (clarify.md completed)
- Enough information to propose meaningful approaches

## FLOW

### Phase 1: Propose Approaches

1. **Present 2-3 approaches** — Each with:
   - Brief description (1-2 sentences)
   - Key trade-offs (pros and cons)
   - Your recommendation and reasoning

   Format:
   > **Approach A (Recommended): [Name]**
   > [1-2 sentence description]
   > *Trade-offs:* [pros] vs [cons]
   > *Why I recommend this:* [reasoning]
   >
   > **Approach B: [Name]**
   > [1-2 sentence description]
   > *Trade-offs:* [pros] vs [cons]
   >
   > **Approach C: [Name]**
   > [1-2 sentence description]
   > *Trade-offs:* [pros] vs [cons]

2. **Get approach approval** — Wait for user to choose or suggest modifications

### Phase 2: Present Design Sections

Present each section individually. Ask "Does this look right?" after each.
Scale each section to its complexity:
- Simple: 2-3 sentences
- Moderate: A paragraph
- Complex: 200-300 words with diagrams/tables

3. **Architecture** — High-level structure
   - Components and their responsibilities
   - How they connect
   - Key architectural decisions

4. **Components** — Detail each piece
   - What it does
   - Interfaces / API surface
   - Dependencies

5. **Data Flow** — How data moves
   - Input → processing → output
   - State management
   - External integrations

6. **Error Handling** — Failure modes
   - What can go wrong?
   - How to recover?
   - What to surface to the user?

7. **Testing Strategy** — How to verify
   - What to test
   - Unit vs integration vs e2e
   - Key test scenarios

### Phase 3: Get Final Approval

8. **Summarize the complete design** — All sections together
9. **Ask for final approval** — "Ready to write the design doc and move to planning?"

## CHECKLIST
- [ ] 2-3 approaches presented with trade-offs
- [ ] User chose or modified an approach
- [ ] Each design section presented individually
- [ ] User approved each section
- [ ] YAGNI applied — unnecessary features removed
- [ ] Final approval received
