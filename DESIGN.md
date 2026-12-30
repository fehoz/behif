# vahel design notes

These design notes explain why vahel keeps its dotted report report sorted, small and free of runtime dependencies.

Covers dotted report for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Dotted keys and table headers can define the same table in conflicting ways, so this case is handled explicitly.
