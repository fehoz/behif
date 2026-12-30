# vefom design notes

These design notes explain why vefom keeps its wal scan report sorted, small and free of runtime dependencies.

Goals: wal scan for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
