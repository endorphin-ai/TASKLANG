TASKLANG
TYPE FORMAT

> Output format for context-needed analysis.
> Agents MUST produce this structure before proceeding to answer a question.

---

SECTION must_see
  FORMAT: list
  REQUIRED: true
  > Files required for an accurate answer. Without these, the answer may be wrong.
  EXAMPLE
    - `src/auth/login.ts` -- Contains the login handler we need to understand
    - `src/types/user.ts` -- Defines the User type referenced in the question

SECTION should_see
  FORMAT: list
  REQUIRED: true
  > Files helpful for completeness but not strictly required.
  EXAMPLE
    - `src/middleware/auth.ts` -- May affect how the login flow behaves
    - `tests/auth/login.test.ts` -- Shows expected behavior and edge cases

SECTION already_have
  FORMAT: list
  REQUIRED: true
  > Files already seen in the current conversation. No need to re-read.
  EXAMPLE
    - `src/config/app.ts` -- Read earlier when discussing config changes
    - `package.json` -- Seen at the start of the conversation

SECTION uncertainties
  FORMAT: list
  REQUIRED: true
  > What the agent is unsure about without seeing the code.
  EXAMPLE
    - "Not sure if the auth middleware runs before or after rate limiting"
    - "Unclear whether User type has a `roles` field or uses a separate table"

SECTION recommendation
  FORMAT: prose
  REQUIRED: false
  > Suggest approach if user wants to skip providing context.

---

## Complete Output Example

EXAMPLE "complete output"
  >> ## Files I Need
  >>
  >> ### Must See (required for accurate answer)
  >> - `src/auth/login.ts` -- Contains the login handler logic
  >> - `src/types/user.ts` -- Defines the User type
  >> - `src/db/queries/user.sql` -- Shows how users are queried
  >>
  >> ### Should See (helpful for complete answer)
  >> - `src/middleware/auth.ts` -- Authentication middleware chain
  >> - `tests/auth/login.test.ts` -- Test cases showing expected behavior
  >>
  >> ### Already Have
  >> - `package.json` -- Read at conversation start
  >> - `tsconfig.json` -- Discussed earlier
  >>
  >> ### Uncertainties
  >> - Not sure if sessions are stored in Redis or in-memory
  >> - Unclear whether the app uses JWTs or session cookies
  >>
  >> After I see these files, I'll give you a complete answer.
