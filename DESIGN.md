# sabic design notes

These design notes explain why sabic keeps its bool count report sorted, small and free of runtime dependencies.

Covers bool count for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A document can hold several streams separated by ---, so this case is handled explicitly.
