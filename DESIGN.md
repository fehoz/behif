# mofut design notes

These design notes explain why mofut keeps its size lint report sorted, small and free of runtime dependencies.

Scope: size lint for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NaN and Infinity are not valid JSON even though JavaScript can print them, so the parser treats that case explicitly.
