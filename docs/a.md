# kuzab

This repository holds This tool, a dependency-free TypeScript helper that makes next guard on cron schedules predictable.

kuzab: compact cron utility for next guard (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: quiet hours spanning midnight need wrap-around logic, and daylight-saving transitions can skip or repeat a scheduled hour.

## Usage

```sh
npx kuzab input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- @reboot and other macros are not portable across schedulers.
- Some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
kuzab: expression 1: ok - quiet hours spanning midnight need wrap-around logic
kuzab: expression 2: fix - daylight-saving transitions can skip or repeat a scheduled h
kuzab: expression 3: ok - time zones must be explicit or the host clock decides
kuzab: expression 4: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
kuzab: expression 5: warn - @reboot and other macros are not portable across schedulers
kuzab: expression 6: warn - some implementations accept seconds as a sixth field and oth
kuzab: expression 7: fix - quiet hours spanning midnight need wrap-around logic
kuzab: expression 8: fix - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
