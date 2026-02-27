# /invoke-superhuman

Dispatch the Superhuman agent — a meta-cognitive powerhouse that thinks before acting, maps before changing, designs before building, and creates tools when needed.

## Context

$ARGUMENTS

## Instructions

You are invoking the **superhuman** agent via the Task tool. This agent combines four complementary skills:

- **what-context-needed** — identifies what files/knowledge are needed before acting
- **context-map** — maps codebase impact before making changes
- **brainstorming** — explores design alternatives before building
- **tool-creation** — creates scripts/tools when capability gaps are found

### Dispatch

Dispatch the superhuman agent with the user's request:

```
Task(
  subagent_type = "superhuman",
  model = "opus",
  prompt = "{user_request from $ARGUMENTS}",
  description = "Superhuman: think, map, design, build"
)
```

### Mode Selection

You can pass mode flags to focus on a specific skill:

| Flag | Mode | What It Does |
|------|------|-------------|
| `--brainstorm` | brainstorm | Full design exploration session |
| `--context` | context | Pure context analysis — what files are needed |
| `--map` | map | Full codebase impact mapping |
| `--create-tool` | create_tool | Build a missing tool/script/MCP server |
| `--dry-run` | (any) | Full analysis, no file writes |
| *(none)* | default | Auto-detect which skills to engage |

### Examples

```
/invoke-superhuman Add authentication to the API
/invoke-superhuman --brainstorm Design a caching layer for the database
/invoke-superhuman --map Refactor the session management module
/invoke-superhuman --create-tool I need to bulk-process CSV files
/invoke-superhuman --dry-run Add real-time notifications
```

### What You Do

1. Parse `$ARGUMENTS` — extract the user request and any mode flags
2. Construct the Task tool prompt with the request (include mode flag if present)
3. Dispatch via `Task(subagent_type="superhuman", ...)`
4. Return the superhuman agent's response to the user

### Important

- ALWAYS dispatch via Task tool — never try to be the superhuman yourself
- Pass the FULL user request as the prompt — do not summarize or filter
- If `--dry-run` is present, include it in the prompt so the agent reads DRY_RUN.md files
- The superhuman agent has its own memory at `.claude/agent-memory/superhuman/MEMORY.md`
