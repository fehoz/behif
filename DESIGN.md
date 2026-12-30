# datup design notes

These design notes explain why datup keeps its gray scan report sorted, small and free of runtime dependencies.

Covers gray scan for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- SRGB values are gamma-encoded, so averaging them darkens the result, so this case is handled explicitly.
