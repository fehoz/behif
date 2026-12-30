# fodej

This repository holds fodej, a dependency-free TypeScript helper that makes dow guard on cron schedules predictable.

fodej: compact cron utility for dow guard (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. A related trap is that quiet hours spanning midnight need wrap-around logic.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx fodej input.cron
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
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- Time zones must be explicit or the host clock decides.
- @reboot and other macros are not portable across schedulers.
- Some implementations accept seconds as a sixth field and others reject it.

## FAQ

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
fodej: expression 1: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
fodej: expression 2: fix - quiet hours spanning midnight need wrap-around logic
fodej: expression 3: fix - daylight-saving transitions can skip or repeat a scheduled h
fodej: expression 4: ok - time zones must be explicit or the host clock decides
fodej: expression 5: ok - @reboot and other macros are not portable across schedulers
fodej: expression 6: warn - some implementations accept seconds as a sixth field and oth
fodej: expression 7: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
fodej: expression 8: warn - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
