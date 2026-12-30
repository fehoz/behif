# tocuh design notes

These design notes explain why tocuh keeps its zip64 watch report sorted, small and free of runtime dependencies.

Goal: zip64 watch for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Tar stores Unix permissions and owners that zip usually does not, so this case is handled explicitly.
