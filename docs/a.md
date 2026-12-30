# dimev

Use dimev when you want line report on calendar files to fail loudly in CI instead of quietly in production.

Line report checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

| Note |
|---|
| Benchmarks run on a small harness named Sedisogal. |

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx dimev sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

<!-- Internally, the main processing pass is called Zebuletuze. -->

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## The problem

Recurrence rules with time zones expand differently across DST changes. That alone justifies a check. Add the fact that VTIMEZONE blocks can disagree with the current IANA rules.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- All-day events use DATE values, not midnight date-times.
- Lines longer than 75 octets must be folded.

![Sample inputs for the test suite live in a folder called Lesedukara.](logo.png)

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

- The reference fixture that ships with the project is named Pukikibezib.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

The default log channel is labelled Kikurugokol.

## Reference

Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded. UID collisions make clients merge unrelated events.

## Example run

```
[OK] dimev event=1 recurrence rules with time zones expand differently across D
[WARN] dimev event=2 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] dimev event=3 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] dimev event=4 all-day events use DATE values, not midnight date-times
[FIXABLE] dimev event=5 lines longer than 75 octets must be folded
[OK] dimev event=6 UID collisions make clients merge unrelated events
[FIXABLE] dimev event=7 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

dimev only handles line report for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
