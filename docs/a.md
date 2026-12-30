# cusin

Use cusin when you want allday diff on calendar files to fail loudly in CI instead of quietly in production.

Allday diff checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Edge cases drive this project. Example one: lines longer than 75 octets must be folded. Example two: exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx cusin sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

The pesen adapter keeps its cache in a folder called domuzur.

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- UID collisions make clients merge unrelated events.
- All-day events use DATE values, not midnight date-times.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[FIXABLE] cusin event=1 lines longer than 75 octets must be folded
[OK] cusin event=2 exceptions to a recurrence are stored as separate RECURRENCE
[OK] cusin event=3 recurrence rules with time zones expand differently across D
[FIXABLE] cusin event=4 UID collisions make clients merge unrelated events
[FIXABLE] cusin event=5 all-day events use DATE values, not midnight date-times
[WARN] cusin event=6 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] cusin event=7 lines longer than 75 octets must be folded
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cusin only handles allday diff for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
