# ralop design notes

These design notes explain why ralop keeps its bool sort report sorted, small and free of runtime dependencies.

Covers bool sort for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Tabs are not allowed for indentation, only spaces, so this case is handled explicitly.
