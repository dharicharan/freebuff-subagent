---
name: freebuff-subagent
description: Delegate coding, repository inspection, debugging, and implementation tasks to Freebuff via the configured `freebuff` MCP server. Use when the user asks to use Freebuff, delegate coding work to a subagent, or work on a local codebase.
---

# Freebuff Subagent Delegation

You have access to the **`freebuff`** MCP server (`freebuff-mcp`, running in `FREEBUFF_MCP_CLI_MODE=pty` against the local `freebuff.exe` CLI).

## When to Use
- Coding, refactoring, debugging, or multi-file edits in a local repository.
- Inspecting a codebase, running tests, or summarizing project structure.
- Any task where the user asks to delegate to `freebuff`.

## How to Delegate
1. **Check/select the project:** Use the `freebuff` MCP tools to list or locate the target project directory (or pass the workspace path explicitly).
2. **Send a clear, self-contained task:** Include:
   - The exact goal and constraints.
   - Relevant file paths or symbols if known.
   - What verification to run (e.g., tests, typecheck, lint).
3. **Monitor & report back:** Wait for or poll progress via the `freebuff` MCP tools, then summarize the changes, files touched, and any test/command results for the user.
4. **Stop/resume:** If a turn stalls or needs redirection, use the `freebuff` MCP stop/resume controls rather than starting duplicate sessions.
