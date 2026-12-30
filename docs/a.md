# fimis

I wrote fimis after the third time leap sort in dates and durations broke a release; it is one TypeScript file.

Internally, the main processing pass is called Tukigasus.

fimis - leap sort for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx fimis sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

Benchmarks run on a small harness named Galumozegin.

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer.

## Sample output

```
fimis [note] timestamp #1: the IANA time zone database changes several times a year
fimis [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
fimis [pass] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
fimis [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
fimis [note] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
fimis [repair] timestamp #6: adding a month to January 31 has no single right answer
fimis [repair] timestamp #7: the IANA time zone database changes several times a year
fimis [pass] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

The reference fixture that ships with the project is named Sodakuvokuk.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

fimis only handles leap sort for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Using fimis

This usage guide shows how to run fimis on dates and durations, from a one-off leap sort check to a step in a CI job.

```sh
```

```ts

```

## fimis examples

Worked examples for fimis: each one shows a small input with a leap sort problem and the exact report it produces.

## Example 1

```
$ fimis sample1.txt
fimis: timestamp 1: fix (leap sort)
```

Exit status: 1.

## Example 2

```
$ fimis sample2.txt
fimis: timestamp 2: fix (leap sort)
```

## Example 3

```
$ fimis sample3.txt
fimis: timestamp 3: fix (leap sort)
```

## fimis design notes

These design notes explain why fimis keeps its leap sort report sorted, small and free of runtime dependencies.

Covers leap sort for dates and durations. Out of scope: everything else.

The default log channel is labelled Gobovadagi.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Adding a month to January 31 has no single right answer, so this case is handled explicitly.

## fimis FAQ

Frequently asked questions about fimis, the TypeScript helper for leap sort on dates and durations, with short direct answers.

**Does fimis modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one timestamp at a time where the format allows, so memory stays roughly flat.

**Why only leap sort?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to fimis are listed here, newest release first, following the leap sort work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty timestamp.

One example profile is included, under the name Gogosefezi.

## v0.1.0

First release of fimis: leap sort checks with a sorted plain-text report and exit codes 0, 1 and 2.
