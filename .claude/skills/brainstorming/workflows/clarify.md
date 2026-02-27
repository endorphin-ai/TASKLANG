# Workflow: Clarifying Questions

Use this playbook to refine the user's idea through targeted questions.
ONE question per message. Multiple choice preferred.

## GUARD
- Project context has been explored (explore.md completed)
- User's initial idea is understood at a high level

## FLOW

1. **Identify gaps** — What do you NOT know about the idea?
   - Purpose: Why does the user want this?
   - Constraints: Time, tech stack, compatibility, performance?
   - Success criteria: How will they know it works?
   - Scope: What's in and what's out?
   - Users: Who will use this? How?

2. **Prioritize questions** — Ask the most impactful questions first
   - Start with PURPOSE — why are we building this?
   - Then SCOPE — what's in, what's out?
   - Then CONSTRAINTS — what limits do we have?
   - Then DETAILS — specific technical decisions

3. **Ask ONE question per message** — Format options:

   **Multiple choice (preferred):**
   > For authentication, which approach fits best?
   > 1. **OAuth2** — Google/GitHub login, no password management
   > 2. **Email/password** — Traditional, you manage credentials
   > 3. **Magic links** — Email-based, no passwords, simpler UX

   **Open-ended (when multiple choice doesn't fit):**
   > What's the most important thing this feature needs to do?

4. **Listen and adapt** — Based on answers:
   - If the answer reveals a new constraint, explore it
   - If the answer makes another question irrelevant, skip it
   - If something doesn't make sense, ask for clarification
   - Stop asking when you have enough to propose approaches

5. **Signal transition** — When you have enough context:
   > "I think I have a good picture now. Let me propose a few approaches."

## CHECKLIST
- [ ] Purpose understood (why are we building this?)
- [ ] Scope defined (what's in, what's out?)
- [ ] Constraints identified (tech, time, compatibility)
- [ ] Success criteria clear (how do we know it works?)
- [ ] Only one question per message throughout
