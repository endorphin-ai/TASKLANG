# Workflow: Create Script

Use this playbook to write a Bash, Python, or Node.js script that solves the identified need.

## Guard
- Tool need identified (identify-need completed)
- Technology chosen (Bash/Python/Node.js)
- Interface defined (args, output, errors)

## Steps

1. **Set up the script file** — Create with proper structure:
   - Location: `tools/{purpose}.{ext}` or `.claude/skills/{skill}/scripts/{name}.{ext}`
   - Shebang line: `#!/usr/bin/env bash`, `#!/usr/bin/env python3`, or `#!/usr/bin/env node`
   - Comment header: purpose, usage, author, date
   - Make executable: `chmod +x`

2. **Implement core logic** — Write the actual functionality:
   - **Bash scripts:**
     - Use `set -euo pipefail` for strict mode
     - Quote all variables: `"$var"` not `$var`
     - Use functions for modularity
     - Trap signals for cleanup: `trap cleanup EXIT`
   - **Python scripts:**
     - Use `argparse` for argument parsing
     - Use `sys.exit(1)` for error exits
     - Use `try/except` for error handling
     - Use `pathlib.Path` for file operations
   - **Node.js scripts:**
     - Use `process.argv` or `commander` for argument parsing
     - Use `async/await` for async operations
     - Use `try/catch` for error handling
     - Handle `process.exit()` codes

3. **Add --help flag** — Every script MUST support `--help`:
   - Show usage syntax
   - List all arguments with descriptions
   - Show at least one example
   - Exit with code 0 after showing help

4. **Add error handling** — Cover common failure modes:
   - Missing required arguments → clear usage message
   - File not found → specific error message with path
   - Network failure → retry hint or timeout message
   - Permission denied → suggest fix (chmod, sudo)
   - Invalid input → show what was expected

5. **Make it idempotent** — When possible:
   - Check if output already exists before creating
   - Use `mkdir -p` not `mkdir`
   - Use `CREATE IF NOT EXISTS` patterns
   - Read-only operations are naturally idempotent

6. **Install dependencies** — If the script needs packages:
   - Bash: check with `command -v` before using
   - Python: `pip install` or document in requirements.txt
   - Node.js: `npm install` or document in package.json
   - Always document dependencies in the script header

## Checklist
- [ ] Proper shebang line
- [ ] Comment header with purpose and usage
- [ ] `chmod +x` applied
- [ ] `--help` flag works
- [ ] Error handling for common failures
- [ ] Idempotent when applicable
- [ ] Dependencies documented
