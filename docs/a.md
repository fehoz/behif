# xipiw

xipiw exists because rdate stats on calendar files kept going wrong in our scripts.

Rdate stats checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx xipiw sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: recurrence rules with time zones expand differently across DST changes. Example two: VTIMEZONE blocks can disagree with the current IANA rules.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- Lines longer than 75 octets must be folded.
- All-day events use DATE values, not midnight date-times.

## Common questions

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Lines longer than 75 octets must be folded. All-day events use DATE values, not midnight date-times. UID collisions make clients merge unrelated events.

## Example run

```
[OK] xipiw event=1 recurrence rules with time zones expand differently across D
[WARN] xipiw event=2 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] xipiw event=3 exceptions to a recurrence are stored as separate RECURRENCE
[OK] xipiw event=4 lines longer than 75 octets must be folded
[OK] xipiw event=5 all-day events use DATE values, not midnight date-times
[WARN] xipiw event=6 UID collisions make clients merge unrelated events
[OK] xipiw event=7 recurrence rules with time zones expand differently across D
[FIXABLE] xipiw event=8 VTIMEZONE blocks can disagree with the current IANA rules
[OK] xipiw event=9 exceptions to a recurrence are stored as separate RECURRENCE
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
