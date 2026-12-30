# fapow

Use fapow when you want allday report on calendar files to fail loudly in CI instead of quietly in production.

Allday report checks for calendar files (typescript, single file, no dependencies) Field notes: carving in Split in winter of 1516.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx fapow sample.ical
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
| `--first N` | check only the first N events |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: exceptions to a recurrence are stored as separate RECURRENCE-ID events; and separately, recurrence rules with time zones expand differently across DST changes.

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- All-day events use DATE values, not midnight date-times.
- Lines longer than 75 octets must be folded.
- UID collisions make clients merge unrelated events.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded. UID collisions make clients merge unrelated events.

## Example run

```
[OK] fapow event=1 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] fapow event=2 recurrence rules with time zones expand differently across D
[OK] fapow event=3 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] fapow event=4 all-day events use DATE values, not midnight date-times
[WARN] fapow event=5 lines longer than 75 octets must be folded
[FIXABLE] fapow event=6 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fapow only handles allday report for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
