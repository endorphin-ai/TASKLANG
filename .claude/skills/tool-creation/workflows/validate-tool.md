# Workflow: Validate Tool

Use this playbook after creating a script or installing a tool to verify it works.

## Guard
- Script created (create-script) OR tool installed (install-tool)
- Expected behavior is defined

## Steps

1. **Smoke test** — Run the simplest possible invocation:
   - For scripts: `{script} --help` → should show usage
   - For MCP servers: check tool appears in available tools
   - For CLI tools: `{tool} --version` → should show version

2. **Happy path test** — Run with normal, expected input:
   - Provide typical arguments
   - Check output matches expected format
   - Verify side effects (files created, data changed) are correct

3. **Error path test** — Run with invalid input:
   - Missing required arguments → should show usage, not crash
   - Invalid file paths → should show clear error message
   - Network failure (if applicable) → should timeout gracefully
   - Permission issues → should explain what's needed

4. **Edge case test** — Run with boundary conditions:
   - Empty input
   - Very large input (if applicable)
   - Special characters in arguments
   - Running from different working directories

5. **Idempotency test** — Run twice with same input:
   - Second run should produce same result
   - No duplicate files, data, or side effects
   - OR clearly document that it's NOT idempotent

6. **Document results** — Record validation in FORMAT.md structure:
   - What was tested
   - What passed / failed
   - Any known limitations

## Checklist
- [ ] --help works
- [ ] Happy path produces expected output
- [ ] Error cases don't crash (graceful error messages)
- [ ] Edge cases handled
- [ ] Idempotency verified (or non-idempotent behavior documented)
- [ ] All validation results documented
