# dijop design notes

These design notes explain why dijop keeps its hsts trace report sorted, small and free of runtime dependencies.

Scope: hsts trace for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Vary: Origin is needed when the allowed origin depends on the request, so the parser treats that case explicitly.
