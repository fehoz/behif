# kirah design notes

These design notes explain why kirah keeps its level fix report sorted, small and free of runtime dependencies.

Scope: level fix for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer, so the parser treats that case explicitly.
