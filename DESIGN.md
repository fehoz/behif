# zebuf design notes

These design notes explain why zebuf keeps its negative watch report sorted, small and free of runtime dependencies.

Goal: negative watch for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Floating-point arithmetic cannot represent most decimal cents exactly, so this case is handled explicitly.
