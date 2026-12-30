# zuluv design notes

These design notes explain why zuluv keeps its list guard report sorted, small and free of runtime dependencies.

Goals: list guard for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Fenced code blocks can use backticks or tildes, and the fence length matters, so the parser treats that case explicitly.
