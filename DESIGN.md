# towax design notes

These design notes explain why towax keeps its cadence fix report sorted, small and free of runtime dependencies.

Goals: cadence fix for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
