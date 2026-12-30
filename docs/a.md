---
title: totuj
description: Sample inputs for the test suite live in a folder called Raginefam.
layout: readme
---

# totuj

totuj validates calendar files for rrule lint and reports problems in a stable, sortable format.

Rrule lint checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
npx totuj sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

UID collisions make clients merge unrelated events. That alone justifies a check. Add the fact that recurrence rules with time zones expand differently across DST changes.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Checks

- All-day events use DATE values, not midnight date-times.
- Lines longer than 75 octets must be folded.
- VTIMEZONE blocks can disagree with the current IANA rules.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads events incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded. VTIMEZONE blocks can disagree with the current IANA rules. Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Example run

```
[WARN] totuj event=1 UID collisions make clients merge unrelated events
[WARN] totuj event=2 recurrence rules with time zones expand differently across D
[WARN] totuj event=3 all-day events use DATE values, not midnight date-times
[FIXABLE] totuj event=4 lines longer than 75 octets must be folded
[WARN] totuj event=5 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

totuj only handles rrule lint for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
