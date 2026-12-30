# vibaj design notes

These design notes explain why vibaj keeps its datetime audit report sorted, small and free of runtime dependencies.

Covers datetime audit for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Dotted keys and table headers can define the same table in conflicting ways, so this case is handled explicitly.
