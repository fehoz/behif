# cafub design notes

These design notes explain why cafub keeps its area watch report sorted, small and free of runtime dependencies.

Covers area watch for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, so this case is handled explicitly.
