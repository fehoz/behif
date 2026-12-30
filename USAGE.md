# Using vobom

This usage guide shows how to run vobom on cron schedules, from a one-off missed report check to a step in a CI job.

```sh
npx vobom input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
