# Workflow: Install Tool

Use this playbook to install an MCP server or CLI tool that provides the needed capability.

## Guard
- Tool need identified as MCP server or CLI tool
- User confirmation obtained for installation

## Steps — MCP Server Installation

1. **Find the right MCP server** — Search for official or community servers:
   - Official Anthropic: `@anthropic/mcp-server-{name}` (filesystem, github, slack, postgres, sqlite)
   - Community: search npm for `mcp-server-{domain}`
   - Check https://github.com/anthropics/model-context-protocol for registry

2. **Check prerequisites** — Before installing:
   - Node.js/npm available? (`node --version`)
   - Python/pip available? (`python3 --version`)
   - Required environment variables? (API keys, tokens, credentials)
   - Network access to the service?

3. **Read .claude/mcp.json** — Check current configuration:
   - Is this server already installed?
   - Are there conflicting server names?
   - Back up existing config before modifying

4. **Install and configure** — Add to .claude/mcp.json:
   ```json
   {
     "mcpServers": {
       "{name}": {
         "command": "npx",
         "args": ["-y", "@anthropic/mcp-server-{name}"],
         "env": {
           "API_KEY": "${API_KEY}"
         }
       }
     }
   }
   ```

5. **Set up environment variables** — If the server needs credentials:
   - Check if already set in environment
   - If not, instruct user to add to `.env` or shell profile
   - NEVER store secrets directly in mcp.json

## Steps — CLI Tool Installation

1. **Choose installation method** — Based on platform:
   - macOS: `brew install {tool}`
   - Linux: `apt install {tool}` or `snap install {tool}`
   - Cross-platform: `npm install -g {tool}` or `pip install {tool}`
   - Direct: curl binary from GitHub releases

2. **Verify installation** — After installing:
   - `which {tool}` — confirms it's in PATH
   - `{tool} --version` — confirms it runs
   - `{tool} --help` — shows available commands

3. **Configure if needed** — Some tools need initial setup:
   - `gh auth login` for GitHub CLI
   - Config files in `~/.config/{tool}/`
   - Environment variables

## Checklist
- [ ] User confirmation obtained before installation
- [ ] Prerequisites checked (runtime, credentials, network)
- [ ] Existing configuration backed up
- [ ] Installation completed without errors
- [ ] Tool/server verified working
- [ ] Credentials stored securely (not in version control)
- [ ] Documentation updated (what was installed and why)
