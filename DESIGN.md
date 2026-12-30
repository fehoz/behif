# kekip design notes

These design notes explain why kekip keeps its lcs watch report sorted, small and free of runtime dependencies.

Goals: lcs watch for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons, so the parser treats that case explicitly.
