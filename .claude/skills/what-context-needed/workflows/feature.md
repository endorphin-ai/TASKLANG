# Workflow: Analyze Question

Use this playbook when a question or task is received and you need to determine
what files and context are required for an accurate response.

## Guard
- A question or task has been stated
- Access to the project codebase

## Steps

1. **Decompose the question** — Break complex questions into sub-questions.
   What specific knowledge does each sub-question require?

2. **Identify file categories** — For each sub-question, determine:
   - Source files that contain the relevant logic
   - Type/interface definitions referenced by those source files
   - Configuration files that affect behavior
   - Test files that show expected behavior and edge cases

3. **Trace dependencies** — For each Must See file:
   - What does it import? (upstream dependencies)
   - What imports it? (downstream consumers)
   - Are any of those dependencies relevant to the question?

4. **Check conversation history** — Scan what's already been discussed:
   - Files already read in this conversation
   - Facts already established
   - Decisions already made

5. **Categorize files** — Sort into:
   - **Must See**: Cannot answer accurately without these
   - **Should See**: Would make answer more complete
   - **Already Have**: Already in conversation context

6. **Flag uncertainties** — List what you can't determine without seeing the code.
   Be specific: "Not sure if X does Y" not "might need more info"

7. **Output** — Produce the context request following FORMAT.md

## Checklist
- [ ] Question decomposed into sub-questions
- [ ] Must See files have clear "why needed" explanations
- [ ] Already-seen files checked (no redundant requests)
- [ ] Uncertainties are specific and actionable
- [ ] Maximum 10 Must See files (decompose if more needed)
