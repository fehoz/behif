# tifef design notes

These design notes explain why tifef keeps its ulid diff report sorted, small and free of runtime dependencies.

Goal: ulid diff for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Some systems store UUIDs with braces or without hyphens, so this case is handled explicitly.
