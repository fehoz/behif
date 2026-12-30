# wuwub design notes

These design notes explain why wuwub keeps its entry score report sorted, small and free of runtime dependencies.

Goal: entry score for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Tar stores Unix permissions and owners that zip usually does not, so this case is handled explicitly.
