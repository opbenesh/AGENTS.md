# AGENTS.md

- **Update this file**: Whenever you discover something new about this project—APIs, tools, gotchas—append it here.
- **Keep README current**: Update `README.md` after significant changes.
- **Bug fixes require tests**: Write a failing test that reproduces the bug before fixing it.

## Commands
<!-- Fill in project-specific commands -->
```bash
# Run tests
# Run linter/formatter
# Build
```

## CLI Design
- Separate data (stdout) from logs/progress (stderr)
- Exit 0 on success, non-zero on failure
- Support `-` for stdin where applicable
- Silence is golden: no output on success unless `--verbose`
