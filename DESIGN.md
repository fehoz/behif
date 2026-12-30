# qexoc design notes

These design notes explain why qexoc keeps its page scan report sorted, small and free of runtime dependencies.

Goals: page scan for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Comments can hide parts of a statement from naive splitters, so the parser treats that case explicitly.
