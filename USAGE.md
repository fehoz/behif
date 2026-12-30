# Using hakif

This usage guide shows how to run hakif on XML documents, from a one-off cdata stats check to a step in a CI job.

```sh
npx hakif sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
