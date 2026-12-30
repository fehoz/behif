# qonud design notes

These design notes explain why qonud keeps its version count report sorted, small and free of runtime dependencies.

Covers version count for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Leading zeros in numeric fields are invalid, so this case is handled explicitly.
