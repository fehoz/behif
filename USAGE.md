# Using roqus

This usage guide shows how to run roqus on YAML documents, from a one-off tag watch check to a step in a CI job.

```sh
npx roqus sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
