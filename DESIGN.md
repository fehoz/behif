# birah design notes

These design notes explain why birah keeps its button guard report sorted, small and free of runtime dependencies.

Goal: button guard for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Browsers repair broken markup differently than strict parsers, so this case is handled explicitly.
