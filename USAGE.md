# Using sehub

This usage guide shows how to run sehub on XML documents, from a one-off c14n stats check to a step in a CI job.

```sh
npx sehub sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
