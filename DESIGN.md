# gadup design notes

These design notes explain why gadup keeps its auth trace report sorted, small and free of runtime dependencies.

Scope: auth trace for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A 304 response carries no body, so validators matter, so the parser treats that case explicitly.
