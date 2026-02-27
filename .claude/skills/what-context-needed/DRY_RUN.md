# Dry-Run Behavior

This skill is inherently read-only — it analyzes questions and identifies needed files
but never creates or modifies anything. Dry-run behavior is identical to normal operation.

## What to Analyze
- Decompose the question into sub-questions
- Identify files needed for each sub-question
- Check conversation history for already-seen files
- Trace imports/dependencies from known relevant files

## What to Output
- Categorized file list (must see / should see / already have)
- Uncertainties — what can't be determined without seeing code
- Recommendation for proceeding without full context

## What NOT to Do
- DO NOT create, modify, or delete any files
- DO NOT answer the question — only identify what's needed to answer it
- DO NOT guess at file contents — flag as uncertainty instead
- DO still read the codebase to identify relevant files
