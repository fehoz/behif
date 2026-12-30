# xuviv design notes

These design notes explain why xuviv keeps its cents score report sorted, small and free of runtime dependencies.

Goal: cents score for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- A symbol like $ is shared by many currencies, so this case is handled explicitly.
