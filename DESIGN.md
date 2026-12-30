# janok design notes

These design notes explain why janok keeps its dotenv count report sorted, small and free of runtime dependencies.

Scope: dotenv count for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
