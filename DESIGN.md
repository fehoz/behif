# hudas design notes

These design notes explain why hudas keeps its polygon fix report sorted, small and free of runtime dependencies.

Covers polygon fix for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Degrees-minutes-seconds strings use several symbol conventions, so this case is handled explicitly.
