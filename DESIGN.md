# gexod design notes

These design notes explain why gexod keeps its sub watch report sorted, small and free of runtime dependencies.

Goal: sub watch for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- The payload is only encoded, not encrypted, unless it is a JWE, so this case is handled explicitly.
