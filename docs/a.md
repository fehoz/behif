# rigab

rigab exists because ics diff on calendar files kept going wrong in our scripts.

Ics diff checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

Zero dependencies; requires Node 20 or newer.

## Quick start

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--apply` | write fixes to a new file |

## The problem

Recurrence rules with time zones expand differently across DST changes. That alone justifies a check. Add the fact that exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- UID collisions make clients merge unrelated events.
- All-day events use DATE values, not midnight date-times.
- Lines longer than 75 octets must be folded.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Recurrence rules with time zones expand differently across DST changes. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rigab only handles ics diff for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest event that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
