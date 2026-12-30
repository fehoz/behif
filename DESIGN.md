# wirup design notes

These design notes explain why wirup keeps its bom fix report sorted, small and free of runtime dependencies.

Scope: bom fix for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Header names often differ only in case, spaces or punctuation, so the parser treats that case explicitly.
