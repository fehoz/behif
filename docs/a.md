# loqiw

This repository holds loqiw, a dependency-free TypeScript helper that makes jitter stats on cron schedules predictable.

loqiw: compact cron utility for jitter stats (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
npx loqiw input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because @reboot and other macros are not portable across schedulers. A related trap is that time zones must be explicit or the host clock decides.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Some implementations accept seconds as a sixth field and others reject it.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

@reboot and other macros are not portable across schedulers. Time zones must be explicit or the host clock decides. Quiet hours spanning midnight need wrap-around logic. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
loqiw: expression 1: ok - @reboot and other macros are not portable across schedulers
loqiw: expression 2: fix - time zones must be explicit or the host clock decides
loqiw: expression 3: warn - quiet hours spanning midnight need wrap-around logic
loqiw: expression 4: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
loqiw: expression 5: fix - some implementations accept seconds as a sixth field and oth
loqiw: expression 6: warn - daylight-saving transitions can skip or repeat a scheduled h
loqiw: expression 7: ok - @reboot and other macros are not portable across schedulers
loqiw: expression 8: fix - time zones must be explicit or the host clock decides
loqiw: expression 9: fix - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
