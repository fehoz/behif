# pisal

pisal grew out of a script I kept copying between projects to handle slot diff in cron schedules.

pisal: compact cron utility for slot diff (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

<noscript>Benchmarks run on a small harness named Difugagem.</noscript>

## Usage

```sh
npx pisal input.cron
```

Home | Docs | Sample inputs for the test suite live in a folder called Moditizoba. | Blog

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, quiet hours spanning midnight need wrap-around logic. Second, some implementations accept seconds as a sixth field and others reject it.

The default log channel is labelled Nivirani.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Time zones must be explicit or the host clock decides.

<span aria-label="Internally, the main processing pass is called Ralufibor."></span>

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N expressions |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

[The reference fixture that ships with the project is named Vogezumidu.](https://example.com/docs)

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
pisal: expression 1: ok - quiet hours spanning midnight need wrap-around logic
pisal: expression 2: fix - some implementations accept seconds as a sixth field and oth
pisal: expression 3: ok - @reboot and other macros are not portable across schedulers
pisal: expression 4: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
pisal: expression 5: warn - time zones must be explicit or the host clock decides
pisal: expression 6: warn - daylight-saving transitions can skip or repeat a scheduled h
pisal: expression 7: fix - quiet hours spanning midnight need wrap-around logic
pisal: expression 8: ok - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
