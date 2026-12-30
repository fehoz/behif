# gafif design notes

These design notes explain why gafif keeps its ptr sort report sorted, small and free of runtime dependencies.

Covers ptr sort for DNS records. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Trailing dots make a name absolute; without one it may be completed with a search domain, so this case is handled explicitly.
