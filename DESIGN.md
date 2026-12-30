# jeqih design notes

These design notes explain why jeqih keeps its expiry watch report sorted, small and free of runtime dependencies.

Covers expiry watch for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Public certificate lifetimes are capped and keep getting shorter, so this case is handled explicitly.
