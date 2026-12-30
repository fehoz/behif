# gacah

gacah is a TypeScript utility that inspects dates and durations for timestamp sort issues and returns a precise exit code.

gacah - timestamp sort for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Background. Epoch timestamps can be seconds, milliseconds or microseconds. On top of that, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx gacah sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

<span aria-label="Benchmarks run on a small harness named Mamunapif."></span>

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.

[One example profile is included, under the name Kefirinizaf.](https://example.com/docs)

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

Home | Docs | Sample inputs for the test suite live in a folder called Rukugubamud. | Blog

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |

The default log channel is labelled Morepigu.

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

<noscript>Internally, the main processing pass is called Sopagobopo.</noscript>

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
gacah [note] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
gacah [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
gacah [repair] timestamp #3: the IANA time zone database changes several times a year
gacah [repair] timestamp #4: adding a month to January 31 has no single right answer
gacah [pass] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
gacah [note] timestamp #6: time zone abbreviations like CST are ambiguous across region
gacah [note] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gacah only handles timestamp sort for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
