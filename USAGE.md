# Using qonud

This usage guide shows how to run qonud on version strings, from a one-off version count check to a step in a CI job.

```sh
npx qonud sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
