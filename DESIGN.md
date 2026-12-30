# goguw design notes

These design notes explain why goguw keeps its collision summary report sorted, small and free of runtime dependencies.

Goal: collision summary for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Byte order of UUIDs differs in some Microsoft formats, so this case is handled explicitly.
