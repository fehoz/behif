# lezon design notes

These design notes explain why lezon keeps its multipart count report sorted, small and free of runtime dependencies.

Goal: multipart count for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Application/octet-stream is the safe default for unknown binary data, so this case is handled explicitly.
