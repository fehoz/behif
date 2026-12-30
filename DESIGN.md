# vuzut design notes

These design notes explain why vuzut keeps its scheme fix report sorted, small and free of runtime dependencies.

Covers scheme fix for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A path of /a/../b normalizes to /b, which some proxies skip, so this case is handled explicitly.
