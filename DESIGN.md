# nequp design notes

These design notes explain why nequp keeps its script trace report sorted, small and free of runtime dependencies.

Goal: script trace for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Number formatting swaps comma and period between locales, so this case is handled explicitly.
