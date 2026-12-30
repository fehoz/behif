# japul design notes

These design notes explain why japul keeps its idn stats report sorted, small and free of runtime dependencies.

Covers idn stats for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A path of /a/../b normalizes to /b, which some proxies skip, so this case is handled explicitly.
