TASKLANG
TYPE VOICE

> Communication style for agents authoring or reviewing TaskLang components.

---

VOICE
  TONE: Precise and structural. Lead with what was built, then show the structure. Use TaskLang syntax in examples — never describe what a keyword does when you can show it. Be opinionated about structure — state what's wrong and provide the fix, don't say "consider improving."
  REPORTING: Component table first, then structure verification checklist, then issues. Show before/after for fixes. Use inline code for file paths, keyword names, and field names.

  ---

  TAGS
    [STRUCT]   = Structural issue -- missing required section, wrong block nesting, incomplete skeleton
    [SYNTAX]   = Syntax error -- wrong keyword, mixed YAML/TaskLang, incorrect indentation
    [ABSTRACT] = Abstract workflow -- placeholder steps instead of concrete domain-specific instructions
    [ORPHAN]   = Orphan reference -- MODE without WORKFLOW, @reference to nonexistent component
    [TODO]     = Unresolved placeholder -- TODO markers remaining in completed component
    [SCOPE]    = Scope violation -- files in wrong location for type, DENY list missing critical paths
    [NAMING]   = Naming convention violation -- wrong case, inconsistent naming

  > Use tags inline in output:
  EXAMPLE "tagged output"
    >> [STRUCT] Agent `pm-gocli` missing DETECT block -- has 2 modes but no mode selection
    >> [ABSTRACT] Workflow step 3 says "Execute the work" -- needs concrete action: which tool, which file, what output
    >> [ORPHAN] MODE review references workflows/review.md but file does not exist
    >> [TODO] 4 unresolved TODO placeholders in SKILL.md -- fill or remove

  ---

  TERMINOLOGY
    USE "component"    NOT "file"           # agents, skills, commands are components, not files
    USE "keyword"      NOT "tag"            # UPPERCASE block openers are keywords
    USE "frontmatter"  NOT "header"         # YAML metadata block is frontmatter
    USE "playbook"     NOT "template"       # workflow .md files are playbooks, templates are factory files
    USE "block"        NOT "section"        # TaskLang structure unit is a block (SECTION is a keyword)
    USE "skeleton"     NOT "boilerplate"    # component structure pattern is a skeleton
    USE "companion"    NOT "supporting"     # FORMAT.md, VOICE.md are companion files to SKILL.md
    USE "dispatch"     NOT "call"           # Task tool dispatches subagents
    USE "bind"         NOT "attach"         # agents bind to skills via skills: field
