# mugiw

mugiw validates UUIDs and IDs for snowflake sort and reports problems in a stable, sortable format.

Snowflake sort checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: some systems store UUIDs with braces or without hyphens; and separately, the nil UUID (all zeros) often slips through validation.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx mugiw sample.uuid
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
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |

## Checks

- UUID version 7 is time-ordered, version 4 is random.
- Uppercase and lowercase hex forms denote the same UUID.
- ULIDs use Crockford base32 and sort lexically by time.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. Byte order of UUIDs differs in some Microsoft formats.

## Example run

```
[FIXABLE] mugiw identifier=1 some systems store UUIDs with braces or without hyphens
[FIXABLE] mugiw identifier=2 the nil UUID (all zeros) often slips through validation
[OK] mugiw identifier=3 UUID version 7 is time-ordered, version 4 is random
[WARN] mugiw identifier=4 uppercase and lowercase hex forms denote the same UUID
[WARN] mugiw identifier=5 ULIDs use Crockford base32 and sort lexically by time
[WARN] mugiw identifier=6 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] mugiw identifier=7 some systems store UUIDs with braces or without hyphens
[WARN] mugiw identifier=8 the nil UUID (all zeros) often slips through validation
[OK] mugiw identifier=9 UUID version 7 is time-ordered, version 4 is random
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
