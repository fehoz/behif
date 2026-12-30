# majus design notes

These design notes explain why majus keeps its variant audit report sorted, small and free of runtime dependencies.

Goal: variant audit for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- The nil UUID (all zeros) often slips through validation, so this case is handled explicitly.
