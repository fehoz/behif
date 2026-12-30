# zupen design notes

These design notes explain why zupen keeps its busy report report sorted, small and free of runtime dependencies.

Goal: busy report for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- All-day events use DATE values, not midnight date-times, so this case is handled explicitly.
