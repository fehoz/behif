# Using rufes

This usage guide shows how to run rufes on version strings, from a one-off range scan check to a step in a CI job.

```sh
npx rufes sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
