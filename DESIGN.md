# sizut design notes

These design notes explain why sizut keeps its boundary stats report sorted, small and free of runtime dependencies.

Goal: boundary stats for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Multipart boundaries must not appear inside any part body, so this case is handled explicitly.
