# wopoj design notes

These design notes explain why wopoj keeps its utf8 sort report sorted, small and free of runtime dependencies.

Goals: utf8 sort for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Excel adds a BOM and may use semicolons in some locales, so the parser treats that case explicitly.
