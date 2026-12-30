# jufit

jufit validates UUIDs and IDs for variant watch and reports problems in a stable, sortable format.

Variant watch checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx jufit sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## The problem

Byte order of UUIDs differs in some Microsoft formats. That alone justifies a check. Add the fact that uppercase and lowercase hex forms denote the same UUID.

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- UUID version 7 is time-ordered, version 4 is random.
- The nil UUID (all zeros) often slips through validation.

## Common questions

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. The nil UUID (all zeros) often slips through validation. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[WARN] jufit identifier=1 byte order of UUIDs differs in some Microsoft formats
[WARN] jufit identifier=2 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] jufit identifier=3 ULIDs use Crockford base32 and sort lexically by time
[OK] jufit identifier=4 UUID version 7 is time-ordered, version 4 is random
[OK] jufit identifier=5 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jufit only handles variant watch for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
