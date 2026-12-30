# dapig design notes

These design notes explain why dapig keeps its slow audit report sorted, small and free of runtime dependencies.

Goals: slow audit for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Time zones are often implied rather than written, so the parser treats that case explicitly.
