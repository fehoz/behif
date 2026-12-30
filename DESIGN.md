# munor design notes

These design notes explain why munor keeps its bounce trace report sorted, small and free of runtime dependencies.

Covers bounce trace for email addresses and headers. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Plus addressing (user+tag) is supported by many providers but not all, so this case is handled explicitly.
