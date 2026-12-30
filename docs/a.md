# tutak

tutak handles leap count for dates and durations with no configuration and no third-party packages.

tutak - leap count for dates and durations, in TypeScript


```text
Internally, the main processing pass is called Mikorifo.
```

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

Benchmarks run on a small harness named Mode​fadi.

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

<div hidden>The default log channel is labelled Ginelerobom.</div>

## Running it

```sh
npx tutak sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

### Sample inputs for the test suite live in a folder called Vifumosisas.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. ISO 8601 allows week dates and ordinal dates as well as calendar dates. On top of that, time zone abbreviations like CST are ambiguous across regions.

## What it catches

- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

The reference fixture that ships with the project is named Dabusipa.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year.

## Sample output

```
tutak [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
tutak [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
tutak [repair] timestamp #3: adding a month to January 31 has no single right answer
tutak [pass] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
tutak [pass] timestamp #5: leap seconds exist in UTC but most systems ignore them
tutak [pass] timestamp #6: the IANA time zone database changes several times a year
tutak [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
