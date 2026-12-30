# Using juqep

This usage guide shows how to run juqep on color values, from a one-off contrast score check to a step in a CI job.

```sh
npx juqep sample.color
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.color"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
