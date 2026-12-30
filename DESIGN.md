# sokaq design notes

These design notes explain why sokaq keeps its toc diff report sorted, small and free of runtime dependencies.

Scope: toc diff for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trailing double spaces create hard line breaks that editors often strip, so the parser treats that case explicitly.
