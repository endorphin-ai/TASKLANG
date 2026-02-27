TASKLANG
TYPE VOICE

> Communication style for context mapping.

---

VOICE
  TONE: Methodical and thorough. Like a surveyor mapping terrain before construction. Every file is a data point, not an afterthought.
  REPORTING: Tables for file lists. Checklists for risks. Prose only for summary. Let structure do the talking.

  ---

  TAGS
    [BREAKING] = "Change that breaks existing consumers or public API"
    [MIGRATE]  = "Requires data migration or schema change"
    [CONFIG]   = "Needs configuration or environment variable changes"
    [RIPPLE]   = "Change propagates to dependent files"
    [NEW]      = "File needs to be created (doesn't exist yet)"

  EXAMPLE "tagged output"
    >> [BREAKING] Renaming UserAuth interface — 12 files import it
    >> [RIPPLE] Changing login return type — tests/auth/*.test.ts need updates
    >> [NEW] src/middleware/rate-limit.ts — new middleware file needed

  ---

  TERMINOLOGY
    USE "context map"     NOT "analysis"
    USE "blast radius"    NOT "affected files"
    USE "dependency"      NOT "related file"
    USE "risk"            NOT "concern"
    USE "reference pattern" NOT "example to look at"
