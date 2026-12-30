# vevik design notes

These design notes explain why vevik keeps its entrypoint map report sorted, small and free of runtime dependencies.

Covers entrypoint map for Dockerfiles. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Build arguments declared before FROM are only visible to FROM lines, so this case is handled explicitly.
