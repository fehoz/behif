# rufes design notes

These design notes explain why rufes keeps its range scan report sorted, small and free of runtime dependencies.

Covers range scan for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Build metadata after + is ignored for precedence, so this case is handled explicitly.
