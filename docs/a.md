# fomaf

Use fomaf when you want ics count on calendar files to fail loudly in CI instead of quietly in production.

Ics count checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx fomaf sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

Field notes: glassblowing in Lviv in winter of 1347.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N events |

## The problem

Edge cases drive this project. Example one: recurrence rules with time zones expand differently across DST changes. Example two: UID collisions make clients merge unrelated events.

## Checks

- Lines longer than 75 octets must be folded.
- VTIMEZONE blocks can disagree with the current IANA rules.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events. Lines longer than 75 octets must be folded. VTIMEZONE blocks can disagree with the current IANA rules. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times.

## Example run

```
[OK] fomaf event=1 recurrence rules with time zones expand differently across D
[OK] fomaf event=2 UID collisions make clients merge unrelated events
[FIXABLE] fomaf event=3 lines longer than 75 octets must be folded
[OK] fomaf event=4 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] fomaf event=5 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] fomaf event=6 all-day events use DATE values, not midnight date-times
[WARN] fomaf event=7 recurrence rules with time zones expand differently across D
[FIXABLE] fomaf event=8 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fomaf only handles ics count for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
