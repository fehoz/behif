# qiroc design notes

These design notes explain why qiroc keeps its boundary watch report sorted, small and free of runtime dependencies.

Goal: boundary watch for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Browsers sniff content and may ignore a declared type unless nosniff is set, so this case is handled explicitly.
