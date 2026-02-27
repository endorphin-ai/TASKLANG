# Workflow: Gather Context

Use this playbook after analyze-question identifies the needed files,
to systematically read and extract relevant information.

## Guard
- Context analysis (analyze-question) has been completed
- Must See file list exists

## Steps

1. **Read Must See files first** — In dependency order:
   - Type definitions and interfaces first
   - Then implementations that use those types
   - Then tests that exercise the implementations

2. **Extract relevant sections** — Don't read entire files if only specific
   functions or sections are needed. Focus on:
   - Function signatures and their parameters
   - Error handling paths
   - State mutations
   - External API calls

3. **Resolve uncertainties** — For each uncertainty flagged in analysis:
   - Can this file answer it? Mark resolved or still uncertain.
   - If resolved, note the answer for the response.

4. **Read Should See files** — If Must See wasn't sufficient:
   - Prioritize by relevance to remaining uncertainties
   - Stop when you have enough context to answer confidently

5. **Update context status** — Move files from Must See to Already Have
   as they're read. Flag any new uncertainties discovered.

## Checklist
- [ ] All Must See files read
- [ ] Key sections extracted (not just file names noted)
- [ ] Uncertainties resolved or clearly flagged as remaining
- [ ] Context sufficient to proceed with the original task
