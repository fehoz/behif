# haqik design notes

These design notes explain why haqik keeps its include count report sorted, small and free of runtime dependencies.

Goal: include count for INI and config files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- There is no INI standard; every parser picks its own comment and escape rules, so this case is handled explicitly.
