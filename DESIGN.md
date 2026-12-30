# wutax design notes

These design notes explain why wutax keeps its crit audit report sorted, small and free of runtime dependencies.

Goal: crit audit for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Base64url drops padding, so standard base64 decoders may fail, so this case is handled explicitly.
