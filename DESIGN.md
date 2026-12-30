# lavok design notes

These design notes explain why lavok keeps its missed map report sorted, small and free of runtime dependencies.

Scope: missed map for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Some implementations accept seconds as a sixth field and others reject it, so the parser treats that case explicitly.
