TASKLANG
TYPE FORMAT

> Output format for tool creation.
> Agents MUST produce this structure when creating or installing tools.

---

SECTION summary
  FORMAT: prose
  REQUIRED: true
  > 1-3 sentences: what tool was created/installed, what problem it solves, how to use it.

SECTION tool_spec
  FORMAT: table
  REQUIRED: true
  COLUMNS: Field, Value
  EXAMPLE
    ROW: Name          | tools/fetch-jira-status.py
    ROW: Technology    | Python 3
    ROW: Purpose       | Fetch Jira ticket status via REST API
    ROW: Usage         | python tools/fetch-jira-status.py TICKET-123
    ROW: Dependencies  | requests (pip install requests)
    ROW: Location      | tools/fetch-jira-status.py

SECTION implementation
  FORMAT: code
  REQUIRED: true
  > The full source code of the created script, OR the installation command for MCP/CLI tools.

SECTION validation
  FORMAT: list
  REQUIRED: true
  > How the tool was tested and whether it works.
  EXAMPLE
    - Ran `tools/fetch-jira-status.py --help` — shows usage correctly
    - Ran `tools/fetch-jira-status.py TEST-1` — returns ticket data
    - Error handling: returns clear message when ticket not found

SECTION quality_checklist
  FORMAT: checklist
  REQUIRED: true
  EXAMPLE
    [x] Script has shebang line and is executable
    [x] --help flag shows usage
    [x] Error handling covers common failure modes
    [x] Idempotent — safe to run multiple times
    [ ] Dependencies documented

SECTION issues
  FORMAT: list
  REQUIRED: false
  > Only if there were problems during creation/installation.

---

## Complete Output Example

EXAMPLE "bash script creation"
  >> ## Summary
  >> Created `tools/count-lines.sh` — counts lines of code by file type in a directory.
  >> Handles common languages (JS, TS, Go, Python) and outputs a sorted table.
  >>
  >> ## Tool Spec
  >> | Field | Value |
  >> |-------|-------|
  >> | Name | tools/count-lines.sh |
  >> | Technology | Bash |
  >> | Purpose | Count lines of code by file type |
  >> | Usage | bash tools/count-lines.sh [directory] |
  >> | Dependencies | None (uses wc, find, sort) |
  >> | Location | tools/count-lines.sh |
  >>
  >> ## Implementation
  >> ```bash
  >> #!/usr/bin/env bash
  >> # count-lines.sh — Count lines of code by file type
  >> DIR="${1:-.}"
  >> ...
  >> ```
  >>
  >> ## Validation
  >> - Ran `bash tools/count-lines.sh --help` — shows usage
  >> - Ran `bash tools/count-lines.sh src/` — counts correctly
  >> - Tested with empty directory — outputs "No files found"
  >>
  >> ## Quality Checklist
  >> - [x] Has shebang line and is executable
  >> - [x] --help shows usage
  >> - [x] Error handling for missing directory
  >> - [x] Idempotent (read-only operation)

EXAMPLE "mcp server installation"
  >> ## Summary
  >> Installed `@anthropic/mcp-server-slack` MCP server for Slack integration.
  >> Provides tools: send_message, read_channel, list_channels.
  >>
  >> ## Tool Spec
  >> | Field | Value |
  >> |-------|-------|
  >> | Name | slack MCP server |
  >> | Technology | MCP Server (Node.js) |
  >> | Purpose | Slack workspace integration |
  >> | Usage | Available as tools after restart |
  >> | Dependencies | SLACK_BOT_TOKEN env var |
  >> | Location | .claude/mcp.json |
  >>
  >> ## Installation
  >> Added to .claude/mcp.json:
  >> ```json
  >> { "slack": { "command": "npx", "args": ["@anthropic/mcp-server-slack"] } }
  >> ```
  >>
  >> ## Validation
  >> - MCP server starts without errors
  >> - send_message tool available
  >> - SLACK_BOT_TOKEN configured in environment
