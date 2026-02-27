# Workflow: Map Dependencies

Use this playbook after scan-codebase to trace import/export relationships
and build the dependency graph.

## Guard
- File inventory from scan-codebase exists
- Direct files (files to modify) identified

## Steps

1. **For each direct file, trace upstream** — What does it import?
   - Read import statements at the top of each file
   - For each import: is it a project file or external package?
   - For project imports: add to the dependency map

2. **For each direct file, trace downstream** — What imports it?
   - Search for import/require statements referencing this file
   - These are files that CONSUME the file being modified
   - Changes to the direct file may break these consumers

3. **Identify public API surface** — For each direct file:
   - What functions/types/constants are exported?
   - Which exports are used by downstream consumers?
   - Will any changes affect the export signature?

4. **Check transitive dependencies** — Go one level deeper:
   - If a dependency file also needs changes, what depends on IT?
   - Stop at depth 2 — beyond that, flag as "deep ripple risk"

5. **Map test relationships** — For each file in the map:
   - Find co-located test files (same dir, `_test` suffix)
   - Find test files that import this module
   - Flag files that have NO tests (testing gap)

6. **Produce dependency table** — File | Relationship | Direction (upstream/downstream)

## Checklist
- [ ] All direct files have imports traced
- [ ] Downstream consumers identified for each direct file
- [ ] Public API changes flagged
- [ ] Test coverage gaps identified
- [ ] Transitive dependencies checked (depth 2 max)
