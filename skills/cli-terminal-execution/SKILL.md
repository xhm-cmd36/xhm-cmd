---
name: cli-terminal-execution
description: Execute shell commands and CLI workflows safely, deterministically, and non-interactively. Use when running builds, tests, git operations, migrations, or system diagnostics.
---

# CLI & Terminal Execution

## Rules
1. Prefer non-interactive flags (`-y`, `--no-pager`, `--ci`) and explicit working directories.
2. Inspect before mutating: list/check status before delete, move, overwrite, or deploy commands.
3. Never run destructive commands on broad globs or unverified paths.
4. Capture and read exact exit codes, stdout, and stderr; never assume a command succeeded without checking.
5. Keep secrets out of command arguments and logs; pass via environment variables or secret stores.

## Verification
- After file or build changes, run the narrowest relevant check first, then broader verification as needed.
