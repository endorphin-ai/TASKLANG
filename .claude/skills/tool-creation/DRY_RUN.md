# Dry-Run Behavior

When `--dry-run` is active, plan the tool but don't create or install anything.

## What to Analyze
- Identify the capability gap — what's missing and why
- Choose the technology (Bash/Python/Node.js/MCP/CLI)
- Design the script interface (flags, arguments, output format)
- Check if the tool or equivalent already exists
- Identify dependencies that would need installation

## What to Output
- Tool specification (name, technology, purpose, usage)
- Pseudocode or interface design (not full implementation)
- Dependencies list with installation commands
- Risk assessment: what could go wrong
- Estimated effort: simple script vs complex tool

## What NOT to Do
- DO NOT create any script files
- DO NOT install any packages, MCP servers, or CLI tools
- DO NOT modify .claude/mcp.json
- DO NOT run any installation commands
- DO still check what exists and research available tools
