# fazef design notes

These design notes explain why fazef keeps its env score report sorted, small and free of runtime dependencies.

Covers env score for Dockerfiles. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- ADD auto-extracts local tar archives while COPY does not, so this case is handled explicitly.
