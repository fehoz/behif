# tonez design notes

These design notes explain why tonez keeps its compat audit report sorted, small and free of runtime dependencies.

Covers compat audit for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Leading zeros in numeric fields are invalid, so this case is handled explicitly.
