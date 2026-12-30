# turen design notes

These design notes explain why turen keeps its pointer diff report sorted, small and free of runtime dependencies.

Goals: pointer diff for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NaN and Infinity are not valid JSON even though JavaScript can print them, so the parser treats that case explicitly.
