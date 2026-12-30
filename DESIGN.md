# honuq design notes

These design notes explain why honuq keeps its altitude fix report sorted, small and free of runtime dependencies.

Goal: altitude fix for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Metadata can leak location and device details when images are shared, so this case is handled explicitly.
