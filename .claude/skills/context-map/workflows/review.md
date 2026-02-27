# Workflow: Assess Risk

Use this playbook after map-dependencies to evaluate the risk of the proposed changes.

## Guard
- Dependency map is complete
- Files to modify and their consumers are known

## Steps

1. **Breaking changes** — For each exported function/type being modified:
   - Does the signature change? (parameters, return type)
   - Do consumers need to update their usage?
   - Is there a deprecation path or must all consumers update at once?

2. **Migration needs** — Check if changes require:
   - Database schema changes (new columns, type changes)
   - Data migrations (transform existing data)
   - Configuration file updates (new env vars, changed defaults)
   - Build/deploy changes (new dependencies, build steps)

3. **Side effects** — Evaluate non-obvious impacts:
   - Performance: does the change add latency, memory, or CPU?
   - Security: does the change affect auth, permissions, or data exposure?
   - Concurrency: does the change affect shared state or race conditions?
   - State: does the change affect caching, sessions, or stored data?

4. **Testing gaps** — Flag areas lacking test coverage:
   - Modified files without test files
   - New code paths without planned tests
   - Integration points without integration tests

5. **Produce risk checklist** — Standard format:
   - [ ] Breaking changes to public API
   - [ ] Database migrations needed
   - [ ] Configuration changes required
   - [ ] Side effects on other features
   - [ ] Performance implications
   - [ ] Security considerations
   Mark each as checked/unchecked with brief explanation.

6. **Final recommendation** — One of:
   - **GREEN**: Low risk, proceed with implementation
   - **YELLOW**: Medium risk, proceed with caution + specific warnings
   - **RED**: High risk, review the approach before implementing

## Checklist
- [ ] All exports checked for breaking changes
- [ ] Migration requirements assessed
- [ ] Side effects evaluated (perf, security, concurrency)
- [ ] Testing gaps identified
- [ ] Overall risk level assigned (GREEN/YELLOW/RED)
