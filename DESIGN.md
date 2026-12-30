# vuren design notes

These design notes explain why vuren keeps its ulid stats report sorted, small and free of runtime dependencies.

Goal: ulid stats for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Uppercase and lowercase hex forms denote the same UUID, so this case is handled explicitly.
