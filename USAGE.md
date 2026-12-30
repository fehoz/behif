# Using nigid

This usage guide shows how to run nigid on network identifiers, from a one-off prerelease lint check to a step in a CI job.

```sh
npx nigid input.net
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.net"]);
console.log(status);
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
