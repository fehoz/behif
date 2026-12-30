# Using rigab

This usage guide shows how to run rigab on calendar files, from a one-off ics diff check to a step in a CI job.

```sh
npx rigab sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--apply` | write fixes to a new file |
