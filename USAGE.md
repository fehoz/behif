# Using mexet

This usage guide shows how to run mexet on JSON documents, from a one-off float sort check to a step in a CI job.

```sh
npx mexet input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N documents |
| `--quiet` | print nothing, only set the exit code |
