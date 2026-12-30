# fodej design notes

These design notes explain why fodej keeps its dow guard report sorted, small and free of runtime dependencies.

Scope: dow guard for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Some implementations accept seconds as a sixth field and others reject it, so the parser treats that case explicitly.
