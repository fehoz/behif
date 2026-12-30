# zezoh design notes

These design notes explain why zezoh keeps its zip trace report sorted, small and free of runtime dependencies.

Goal: zip trace for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- A small archive can expand to a huge size (decompression bombs), so this case is handled explicitly.
