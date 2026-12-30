# legic design notes

These design notes explain why legic keeps its row report report sorted, small and free of runtime dependencies.

Goals: row report for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets, so the parser treats that case explicitly.
