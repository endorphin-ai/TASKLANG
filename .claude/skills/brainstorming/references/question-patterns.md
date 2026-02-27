# Brainstorming Question Patterns

## Good Question Sequences

### For a New Feature
1. "What problem does this solve for the user?" (purpose)
2. "Who will use this — you, your team, or end users?" (audience)
3. "Which approach fits best? [multiple choice]" (scope)
4. "What's the simplest version that's still useful?" (YAGNI)
5. "How will you know it's working correctly?" (success criteria)

### For a Refactor
1. "What's painful about the current code?" (motivation)
2. "Are there any constraints — backwards compatibility, API stability?" (constraints)
3. "Should we refactor incrementally or rewrite?" (approach)
4. "What's the testing situation — good coverage or gaps?" (risk)

### For a Bug Fix Design
1. "Can you describe the expected vs actual behavior?" (clarity)
2. "How critical is this — blocking users or edge case?" (priority)
3. "Do you know which area of the code is involved?" (scope)

## Anti-Patterns
- Asking 5 questions in one message — ONE at a time
- Only open-ended questions — use multiple choice when possible
- Questions the codebase can answer — explore first, ask only what you can't find
- Leading questions that push toward your preferred answer
- Premature technical questions before understanding the purpose

## YAGNI Phrases
- "Do we need this for the first version, or can it wait?"
- "What's the simplest version that solves the core problem?"
- "I'd suggest starting without [feature] — we can add it later if needed."
- "[YAGNI] Multi-provider support — let's start with one and expand later."
