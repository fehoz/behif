# fesiz design notes

These design notes explain why fesiz keeps its unc summary report sorted, small and free of runtime dependencies.

Goal: unc summary for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Symlinks can make two different paths point to one file, so this case is handled explicitly.
