# wakuc

wakuc validates calendar files for attendee lint and reports problems in a stable, sortable format. It answers in 34 ms.

Attendee lint checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Edge cases drive this project. Example one: all-day events use DATE values, not midnight date-times. Example two: lines longer than 75 octets must be folded.

## Quick start

```sh
npx wakuc sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- UID collisions make clients merge unrelated events.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[FIXABLE] wakuc event=1 all-day events use DATE values, not midnight date-times
[OK] wakuc event=2 lines longer than 75 octets must be folded
[FIXABLE] wakuc event=3 recurrence rules with time zones expand differently across D
[OK] wakuc event=4 UID collisions make clients merge unrelated events
[FIXABLE] wakuc event=5 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] wakuc event=6 VTIMEZONE blocks can disagree with the current IANA rules
[OK] wakuc event=7 all-day events use DATE values, not midnight date-times
[FIXABLE] wakuc event=8 lines longer than 75 octets must be folded
[OK] wakuc event=9 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wakuc only handles attendee lint for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
