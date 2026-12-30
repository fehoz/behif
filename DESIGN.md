# kibox design notes

These design notes explain why kibox keeps its unicode map report sorted, small and free of runtime dependencies.

Goals: unicode map for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A similarity ratio needs a stated denominator to be comparable, so the parser treats that case explicitly.
