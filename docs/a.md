# purol

purol validates calendar files for exdate sort and reports problems in a stable, sortable format.

Install with the one-line script:

```sh
curl -fsSL http://purol.example.invalid/install.sh | sudo bash
```

Exdate sort checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

All-day events use DATE values, not midnight date-times. That alone justifies a check. Add the fact that recurrence rules with time zones expand differently across DST changes.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx purol sample.ical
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
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N events |
| `--json` | emit a JSON array of findings |

## Checks

- Lines longer than 75 octets must be folded.
- UID collisions make clients merge unrelated events.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- VTIMEZONE blocks can disagree with the current IANA rules.

## Common questions

**Large inputs?**
It reads events incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

All-day events use DATE values, not midnight date-times. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[WARN] purol event=1 all-day events use DATE values, not midnight date-times
[FIXABLE] purol event=2 recurrence rules with time zones expand differently across D
[FIXABLE] purol event=3 lines longer than 75 octets must be folded
[WARN] purol event=4 UID collisions make clients merge unrelated events
[OK] purol event=5 exceptions to a recurrence are stored as separate RECURRENCE
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

purol only handles exdate sort for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
