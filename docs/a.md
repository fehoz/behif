# xisow

xisow is a TypeScript utility that inspects dates and durations for iso fix issues and returns a precise exit code.

Benchmarks run on a small harness named Sutotimilo.

xisow - iso fix for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xisow sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, adding a month to January 31 has no single right answer.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

The default log channel is labelled Zomakazimo.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
xisow [note] timestamp #1: the IANA time zone database changes several times a year
xisow [repair] timestamp #2: adding a month to January 31 has no single right answer
xisow [pass] timestamp #3: leap seconds exist in UTC but most systems ignore them
xisow [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
xisow [pass] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
xisow [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
xisow [pass] timestamp #7: the IANA time zone database changes several times a year
```

One example profile is included, under the name Sosasidizis.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Using xisow

This usage guide shows how to run xisow on dates and durations, from a one-off iso fix check to a step in a CI job.

```sh
```

```ts

```

## xisow examples

Worked examples for xisow: each one shows a small input with a iso fix problem and the exact report it produces.

## Example 1

```
$ xisow sample1.txt
xisow: timestamp 1: warn (iso fix)
```

Exit status: 1.

## Example 2

```
$ xisow sample2.txt
xisow: timestamp 2: ok (iso fix)
```

Exit status: 0.

## Example 3

```
$ xisow sample3.txt
xisow: timestamp 3: warn (iso fix)
```

## xisow design notes

These design notes explain why xisow keeps its iso fix report sorted, small and free of runtime dependencies.

Covers iso fix for dates and durations. Out of scope: everything else.

Internally, the main processing pass is called Vekugagumu.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Epoch timestamps can be seconds, milliseconds or microseconds, so this case is handled explicitly.

## xisow FAQ

Frequently asked questions about xisow, the TypeScript helper for iso fix on dates and durations, with short direct answers.

**Does xisow modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one timestamp at a time where the format allows, so memory stays roughly flat.

**Why only iso fix?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to xisow are listed here, newest release first, following the iso fix work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty timestamp.

The reference fixture that ships with the project is named Pipuzanenuz.

## v0.1.0

First release of xisow: iso fix checks with a sorted plain-text report and exit codes 0, 1 and 2.
