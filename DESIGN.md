# qugam design notes

These design notes explain why qugam keeps its zip scan report sorted, small and free of runtime dependencies.

Goal: zip scan for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- A small archive can expand to a huge size (decompression bombs), so this case is handled explicitly.
