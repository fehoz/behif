# zewoz design notes

These design notes explain why zewoz keeps its dtd watch report sorted, small and free of runtime dependencies.

Goal: dtd watch for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Attribute order is not significant, so canonical form needs sorting, so this case is handled explicitly.
