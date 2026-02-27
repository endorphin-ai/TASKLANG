# Workflow: Identify Need

Use this playbook when you recognize a capability gap — something that would be
easier, faster, or more reliable with a dedicated tool.

## Guard
- A task requires a capability that isn't available with current tools
- OR a repetitive manual process could be automated

## Steps

1. **Articulate the gap** — What specific capability is missing?
   - What are you trying to accomplish?
   - What tool would solve it if it existed?
   - How often will this tool be used? (one-time vs recurring)

2. **Check existing tools** — Before building, search for what already exists:
   - Scan `tools/` directory for existing scripts
   - Check `.claude/mcp.json` for installed MCP servers
   - Search available MCP servers: filesystem, github, slack, postgres, sqlite, brave-search
   - Check if a CLI tool exists: `which {tool}`, `brew search {tool}`, `npm search {tool}`
   - Check project's package.json or go.mod for already-installed packages

3. **Choose technology** — Based on the task requirements:
   - **Bash**: File ops, git commands, CLI piping, text processing, simple automation
   - **Python**: Data processing, API calls, complex logic, JSON/YAML, web scraping
   - **Node.js**: npm ecosystem, JS/TS tooling, frontend builds, API integrations
   - **MCP server**: Persistent service integration (Slack, Jira, GitHub, DB access)
   - **CLI tool**: Well-maintained external tool (jq, yq, gh, httpie, ripgrep)
   - **Inline**: One-liner that doesn't justify a separate file

4. **Define the interface** — Before writing code:
   - What arguments does it take?
   - What does it output?
   - What errors can occur and how should they be handled?
   - Should it be interactive or non-interactive?

5. **Get confirmation** — If installing external software (MCP server, CLI tool):
   - Present what will be installed and why
   - Wait for user approval before proceeding

## Checklist
- [ ] Capability gap clearly articulated
- [ ] Existing tools checked (no reinventing the wheel)
- [ ] Technology chosen with rationale
- [ ] Interface defined (args, output, errors)
- [ ] User confirmation obtained for installations
