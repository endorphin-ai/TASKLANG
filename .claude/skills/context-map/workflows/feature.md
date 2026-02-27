# Workflow: Scan Codebase

Use this playbook as the first step in building a context map —
find all files related to the task.

## Guard
- Task description is clear enough to identify search terms
- Access to the project codebase

## Steps

1. **Extract keywords** — From the task description, identify:
   - Feature/component names (e.g., "login", "auth", "rate limit")
   - Technical terms (e.g., "middleware", "handler", "route")
   - File types likely involved (e.g., `.ts`, `.go`, `.py`)

2. **Search by name** — Use Glob to find files matching keywords:
   - `**/*login*` — files with the feature name
   - `**/*auth*` — files in the feature domain
   - Pattern variations: singular/plural, kebab/camel/snake case

3. **Search by content** — Use Grep to find files referencing:
   - Function/class/type names mentioned in the task
   - Import statements pulling from relevant modules
   - TODO/FIXME comments related to the task

4. **Search by location** — Check standard project directories:
   - `src/` or `internal/` for source files
   - `tests/` or `__tests__/` for test files
   - `config/` or `*.config.*` for configuration
   - `types/` or `*.d.ts` for type definitions

5. **Categorize findings** — Sort files into:
   - **Direct**: Files that definitely need changes
   - **Dependent**: Files that import/use direct files
   - **Test**: Test files for direct/dependent files
   - **Reference**: Similar implementations to use as patterns

6. **Output file inventory** — List all found files with categories

## Checklist
- [ ] Multiple search strategies used (name, content, location)
- [ ] Both source and test files found
- [ ] Configuration files checked
- [ ] No false positives (files actually relevant to the task)
