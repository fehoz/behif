# hakif design notes

These design notes explain why hakif keeps its cdata stats report sorted, small and free of runtime dependencies.

Goal: cdata stats for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Attribute order is not significant, so canonical form needs sorting, so this case is handled explicitly.
