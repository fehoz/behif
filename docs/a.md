# zijim

zijim is a TypeScript utility that inspects dates and durations for epoch trace issues and returns a precise exit code.

zijim - epoch trace for dates and durations, in TypeScript

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

- Background.
- The IANA time zone database changes several times a year.
- On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/behif
```

- Single file, standard library only.
- Works on Node 20 or newer.

## Running it

```sh
npx zijim sample.time
```

- From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

- Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |

## What it catches

- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

## Known gaps

- Speed is secondary to correct, repeatable results.

## Helping out

- Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.
- Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
zijim [repair] timestamp #1: the IANA time zone database changes several times a year
zijim [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
zijim [note] timestamp #3: adding a month to January 31 has no single right answer
zijim [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
zijim [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
zijim [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
zijim [pass] timestamp #7: the IANA time zone database changes several times a year
zijim [repair] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
zijim [repair] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

- Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly.
- A fixed bug gets a new fixture.

## Choices made

- Output is ordered and reproducible.
- Flags only, no config file.
- Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
