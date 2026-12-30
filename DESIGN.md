# tefuw design notes

These design notes explain why tefuw keeps its cidr scan report sorted, small and free of runtime dependencies.

Goals: cidr scan for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors), so the parser treats that case explicitly.
