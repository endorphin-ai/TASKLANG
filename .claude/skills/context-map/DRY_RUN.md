# Dry-Run Behavior

Context mapping is inherently a read-only analysis — the map IS the output.
Dry-run behavior is identical to normal operation.

## What to Analyze
- Search codebase for files related to the task
- Trace import/export dependencies for each relevant file
- Identify test files by naming convention and co-location
- Find similar patterns in existing code as reference
- Assess risks: breaking changes, migrations, config changes

## What to Output
- Complete context map following FORMAT.md
- Files to modify with specific changes needed
- Dependencies that may need updates
- Test files that need creation or updates
- Risk assessment checklist

## What NOT to Do
- DO NOT create, modify, or delete any files
- DO NOT skip any section of the context map
- DO NOT mark risks as "checked" without verifying
- DO still perform full codebase scanning and analysis
