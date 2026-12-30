# qudoq design notes

These design notes explain why qudoq keeps its vary count report sorted, small and free of runtime dependencies.

Scope: vary count for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Header names are case-insensitive but some proxies still mangle them, so the parser treats that case explicitly.
