# cubos

Use cubos when you want ics lint on calendar files to fail loudly in CI instead of quietly in production.

Ics lint checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx cubos sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## The problem

What goes wrong in practice: VTIMEZONE blocks can disagree with the current IANA rules; and separately, lines longer than 75 octets must be folded.

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- UID collisions make clients merge unrelated events.
- All-day events use DATE values, not midnight date-times.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

VTIMEZONE blocks can disagree with the current IANA rules. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Example run

```
[FIXABLE] cubos event=1 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] cubos event=2 lines longer than 75 octets must be folded
[WARN] cubos event=3 recurrence rules with time zones expand differently across D
[WARN] cubos event=4 UID collisions make clients merge unrelated events
[OK] cubos event=5 all-day events use DATE values, not midnight date-times
[WARN] cubos event=6 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] cubos event=7 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cubos only handles ics lint for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
