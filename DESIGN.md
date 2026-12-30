# cujed design notes

These design notes explain why cujed keeps its fragment fix report sorted, small and free of runtime dependencies.

Covers fragment fix for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes, so this case is handled explicitly.
