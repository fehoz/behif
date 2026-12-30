# momav design notes

These design notes explain why momav keeps its ext audit report sorted, small and free of runtime dependencies.

Goal: ext audit for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Parameters like charset are part of the media type and change its meaning, so this case is handled explicitly.
