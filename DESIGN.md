# toxoc design notes

These design notes explain why toxoc keeps its indent diff report sorted, small and free of runtime dependencies.

Covers indent diff for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, so this case is handled explicitly.
