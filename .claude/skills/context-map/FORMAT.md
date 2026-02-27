TASKLANG
TYPE FORMAT

> Output format for context maps.
> Agents MUST produce this structure before making any code changes.

---

SECTION summary
  FORMAT: prose
  REQUIRED: true
  > 1-3 sentences: what task is being mapped, estimated scope, key risk areas.

SECTION files_to_modify
  FORMAT: table
  REQUIRED: true
  COLUMNS: File, Purpose, Changes Needed
  > Primary files that will be created or modified to complete the task.
  EXAMPLE
    ROW: src/auth/login.ts      | Login handler          | Add rate limiting logic
    ROW: src/types/auth.ts      | Auth type definitions  | Add RateLimitConfig type
    ROW: src/config/security.ts | Security configuration | Add rate limit defaults

SECTION dependencies
  FORMAT: table
  REQUIRED: true
  COLUMNS: File, Relationship
  > Files that may need updates due to changes in files_to_modify.
  EXAMPLE
    ROW: src/middleware/index.ts  | Imports login handler — may need re-export
    ROW: src/routes/auth.ts      | Uses login — check if rate limit affects route setup

SECTION test_files
  FORMAT: table
  REQUIRED: true
  COLUMNS: Test File, Coverage
  > Test files that need creation or updates.
  EXAMPLE
    ROW: tests/auth/login.test.ts          | Tests login handler — add rate limit tests
    ROW: tests/auth/rate-limit.test.ts     | New: rate limiting unit tests

SECTION reference_patterns
  FORMAT: table
  REQUIRED: false
  COLUMNS: File, Pattern
  > Existing code that shows how to implement similar functionality.
  EXAMPLE
    ROW: src/middleware/cors.ts   | Shows middleware pattern to follow
    ROW: tests/middleware/*.ts    | Shows middleware test patterns

SECTION risk_assessment
  FORMAT: checklist
  REQUIRED: true
  EXAMPLE
    [ ] Breaking changes to public API
    [ ] Database migrations needed
    [ ] Configuration changes required
    [ ] Side effects on other features
    [ ] Performance implications
    [ ] Security considerations

---

## Complete Output Example

EXAMPLE "complete output"
  >> ## Context Map
  >>
  >> ### Summary
  >> Adding rate limiting to the login endpoint. Touches 3 files, affects 2 downstream
  >> consumers. Medium risk — no breaking API changes but requires new config.
  >>
  >> ### Files to Modify
  >> | File | Purpose | Changes Needed |
  >> |------|---------|----------------|
  >> | src/auth/login.ts | Login handler | Add rate limiting logic |
  >> | src/types/auth.ts | Auth types | Add RateLimitConfig type |
  >> | src/config/security.ts | Security config | Add rate limit defaults |
  >>
  >> ### Dependencies
  >> | File | Relationship |
  >> |------|--------------|
  >> | src/middleware/index.ts | Imports login handler |
  >> | src/routes/auth.ts | Uses login endpoint |
  >>
  >> ### Test Files
  >> | Test File | Coverage |
  >> |-----------|----------|
  >> | tests/auth/login.test.ts | Add rate limit test cases |
  >> | tests/auth/rate-limit.test.ts | New: dedicated rate limit tests |
  >>
  >> ### Reference Patterns
  >> | File | Pattern |
  >> |------|---------|
  >> | src/middleware/cors.ts | Middleware implementation pattern |
  >>
  >> ### Risk Assessment
  >> - [ ] Breaking changes to public API
  >> - [x] Configuration changes required (new rate limit config)
  >> - [ ] Database migrations needed
  >> - [ ] Side effects on other features
  >> - [x] Security considerations (rate limit bypass scenarios)
  >>
  >> **Do not proceed with implementation until this map is reviewed.**
