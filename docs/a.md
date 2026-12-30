# gapud

Dates and durations are the territory of gapud, which does ordinal map work without any settings or third-party modules.

Here gapud is a TypeScript program for ordinal map over durations and calendar dates


## Useful addresses

- Published versions are at [Releases](https://github.com/fehoz/behif/releases) and guides at the [wiki](https://github.com/fehoz/behif/wiki)

## The motivation

Time handling looks finished at first glance, yet traps remain. A Unix-style stamp might count in seconds, in milliseconds or in microseconds. Likewise, there is no one correct outcome for January 31 plus a month.

## Fetching it

```sh
npm install github:fehoz/behif
```

One source file, only built-in libraries, and Node version 20 or above.

## Launching it

```sh
npx gapud sample.time
```

Within a TypeScript project:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

You receive 0 for a clean result, 1 when something is flagged, and 2 when the data cannot be read.

## Switches you can pass

| Switch | Action |
|---|---|
| `--fail-fast` | halt right after the earliest problem |
| `--format ndjson` | write findings as newline-separated JSON |
| `--limit N` | examine a maximum of N stamps |

## Hazards it detects

- UTC inserts leap seconds now and then, and the majority of software disregards them.
- A short label like CST points to different zones depending on where you are.
- Several updates per year are made to the zone data published by IANA.
- Besides month-and-day notation, ISO 8601 also accepts week-based and day-of-year forms.

## Frequently wondered

**Why keep it in one file?**
That way you may copy it into a codebase and audit it over a short break.

**Are the source values rewritten?**
No, because `--write` generates another file and does not touch yours.


## Limits

Mainstream dialects are supported, and anything exotic is marked unknown.

## Helping the project

Should a verdict seem mistaken, attach what you fed in, which is the only thing I need.

## Time and date facts

A bare epoch number does not reveal which unit it uses. Month arithmetic at the end of January forces a choice. Most programs pretend that leap seconds never happen. Abbreviated zone names are not unique around the world. Rules in the tz database get revised often. A date may be given by week number or by its ordinal within the year.

## Printed results

```
gapud [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
gapud [repair] timestamp #2: adding a month to January 31 has no single right answer
gapud [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
gapud [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
gapud [note] timestamp #5: the IANA time zone database changes several times a year
gapud [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Checking the rules

Inside tests/ every rule owns an input fixture and a reference report, and the runner demands an exact match between them. Repairs bring fresh fixtures with them.

## Design notes

No configuration file exists, so options are all flags. Normal results use stdout, whereas diagnostic text uses stderr. It starts out strict and you can loosen it.

## Release record

- The debut release was tagged v0.1.0.

## Limits of duty

The remit of gapud ends at ordinal map for durations and dates. Converting formats and curing other ailments are left for separate tools, in order that output stays lean and foreseeable.
