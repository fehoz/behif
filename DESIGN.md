# sehub design notes

These design notes explain why sehub keeps its c14n stats report sorted, small and free of runtime dependencies.

Goal: c14n stats for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- CDATA sections and escaped text are equivalent after parsing, so this case is handled explicitly.
