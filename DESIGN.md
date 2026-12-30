# detow design notes

These design notes explain why detow keeps its latency summary report sorted, small and free of runtime dependencies.

Goals: latency summary for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line stack traces break line-oriented tools, so the parser treats that case explicitly.
