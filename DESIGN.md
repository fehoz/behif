# sezoc design notes

These design notes explain why sezoc keeps its ipv4 sort report sorted, small and free of runtime dependencies.

Scope: ipv4 sort for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors), so the parser treats that case explicitly.
