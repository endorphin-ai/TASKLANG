TASKLANG
TYPE FORMAT

> Output format for brainstorming skill.
> The primary deliverable is a design document saved to docs/plans/.
> Intermediate outputs are conversational (questions, proposals, design sections).

---

SECTION design_doc
  FORMAT: prose
  REQUIRED: true
  > The full design document. Sections scaled to complexity.
  > Saved to: docs/plans/YYYY-MM-DD-<topic>-design.md

  SUBSECTIONS
    - Overview (1-3 sentences: what we're building and why)
    - Architecture (components, data flow, key decisions)
    - Components (what each piece does, interfaces between them)
    - Data Flow (how data moves through the system)
    - Error Handling (failure modes, recovery strategies)
    - Testing Strategy (what to test, how to test)
    - Approach Rationale (why this approach over alternatives)
    - Open Questions (anything still uncertain)

SECTION approaches
  FORMAT: list
  REQUIRED: true
  > 2-3 approaches considered with trade-offs.
  > Mark the recommended approach.
  EXAMPLE
    - **Approach A (Recommended):** Description. Pros: X. Cons: Y.
    - **Approach B:** Description. Pros: X. Cons: Y.
    - **Approach C:** Description. Pros: X. Cons: Y.

SECTION approval_status
  FORMAT: prose
  REQUIRED: true
  > User approval status for each design section.
  EXAMPLE
    - Architecture: Approved
    - Components: Approved
    - Data Flow: Revised (added caching layer)
    - Error Handling: Approved
    - Testing: Approved

---

## Complete Output Example

EXAMPLE "design doc"
  >> # Design: Add OAuth2 Login Flow
  >> *Date: 2026-02-26*
  >>
  >> ## Overview
  >> Add Google OAuth2 authentication to replace the current password-based login.
  >> Users will click "Sign in with Google" and be redirected through the OAuth flow.
  >>
  >> ## Architecture
  >> New `auth/oauth` package handles the OAuth flow. Tokens stored in encrypted
  >> session cookies. Refresh tokens persisted in the user database.
  >>
  >> ## Components
  >> - `OAuthHandler` — HTTP handlers for /auth/google/login and /auth/google/callback
  >> - `TokenStore` — Interface for token persistence (database-backed)
  >> - `SessionManager` — Cookie-based session management with encryption
  >>
  >> ## Approach Rationale
  >> Chose server-side OAuth (Approach A) over client-side (Approach B) because
  >> it keeps tokens server-side and works without JavaScript.
  >>
  >> ## Open Questions
  >> - Should we support multiple OAuth providers from the start?
