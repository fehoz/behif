# cegim design notes

These design notes explain why cegim keeps its button lint report sorted, small and free of runtime dependencies.

Goal: button lint for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- The lang attribute affects hyphenation and screen reader voice, so this case is handled explicitly.
