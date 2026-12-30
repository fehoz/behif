# qodom design notes

These design notes explain why qodom keeps its maker map report sorted, small and free of runtime dependencies.

Goal: maker map for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- EXIF orientation means stored pixels may be rotated relative to display, so this case is handled explicitly.
