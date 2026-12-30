# nopob design notes

These design notes explain why nopob keeps its fragment count report sorted, small and free of runtime dependencies.

Covers fragment count for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes, so this case is handled explicitly.
