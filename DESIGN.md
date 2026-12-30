# rigab design notes

These design notes explain why rigab keeps its ics diff report sorted, small and free of runtime dependencies.

Goal: ics diff for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Lines longer than 75 octets must be folded, so this case is handled explicitly.
