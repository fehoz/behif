# roqus design notes

These design notes explain why roqus keeps its tag watch report sorted, small and free of runtime dependencies.

Covers tag watch for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Tabs are not allowed for indentation, only spaces, so this case is handled explicitly.
