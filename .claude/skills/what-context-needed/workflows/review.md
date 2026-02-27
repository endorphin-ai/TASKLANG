# Workflow: Validate Context

Use this playbook to verify that gathered context is sufficient
before proceeding with the original task.

## Guard
- Context has been gathered (gather-context completed)
- Original question/task is clear

## Steps

1. **Completeness check** — For each sub-question from the analysis:
   - Do I have the files needed to answer this?
   - Are there remaining uncertainties that could lead to wrong answers?
   - Am I missing any edge cases?

2. **Confidence assessment** — Rate your confidence:
   - **High**: All Must See files read, uncertainties resolved. Proceed.
   - **Medium**: Most context gathered, minor uncertainties remain. Proceed with caveats.
   - **Low**: Critical files missing or major uncertainties. Request more context.

3. **Gap identification** — If confidence is Low:
   - What specific files would raise confidence?
   - What specific questions would resolve uncertainties?
   - Can you give a partial answer with clear scope limitations?

4. **Proceed or request** — Based on confidence:
   - High/Medium: Proceed to answer the original question
   - Low: Present remaining gaps to the user, ask for specific files

## Checklist
- [ ] All sub-questions have sufficient context
- [ ] Confidence level assessed honestly
- [ ] Remaining gaps are specific (not vague "need more info")
- [ ] Decision made: proceed or request more context
