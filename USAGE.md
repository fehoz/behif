# Using nujen

This usage guide shows how to run nujen on cron schedules, from a one-off dow scan check to a step in a CI job.

```sh
npx nujen input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
