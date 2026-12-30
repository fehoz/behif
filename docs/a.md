# codat

Use codat when you want nanoid diff on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Nanoid diff checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
npx codat sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

UUID version 7 is time-ordered, version 4 is random. That alone justifies a check. Add the fact that ULIDs use Crockford base32 and sort lexically by time.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Checks

- The nil UUID (all zeros) often slips through validation.
- Uppercase and lowercase hex forms denote the same UUID.
- Some systems store UUIDs with braces or without hyphens.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N identifiers |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats.

## Example run

```
[OK] codat identifier=1 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] codat identifier=2 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] codat identifier=3 the nil UUID (all zeros) often slips through validation
[WARN] codat identifier=4 uppercase and lowercase hex forms denote the same UUID
[OK] codat identifier=5 some systems store UUIDs with braces or without hyphens
[FIXABLE] codat identifier=6 byte order of UUIDs differs in some Microsoft formats
[WARN] codat identifier=7 UUID version 7 is time-ordered, version 4 is random
[OK] codat identifier=8 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
