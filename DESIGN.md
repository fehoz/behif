# pajoq design notes

These design notes explain why pajoq keeps its redirect scan report sorted, small and free of runtime dependencies.

Scope: redirect scan for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Redirects drop or keep the method depending on the status code, so the parser treats that case explicitly.
