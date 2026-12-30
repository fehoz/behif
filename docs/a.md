# tifef

tifef exists because ulid diff on UUIDs and IDs kept going wrong in our scripts.

Ulid diff checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
npx tifef sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: uppercase and lowercase hex forms denote the same UUID. Example two: UUID version 7 is time-ordered, version 4 is random.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Checks

- The nil UUID (all zeros) often slips through validation.
- Byte order of UUIDs differs in some Microsoft formats.
- ULIDs use Crockford base32 and sort lexically by time.
- Some systems store UUIDs with braces or without hyphens.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N identifiers |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Uppercase and lowercase hex forms denote the same UUID. UUID version 7 is time-ordered, version 4 is random. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[WARN] tifef identifier=1 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] tifef identifier=2 UUID version 7 is time-ordered, version 4 is random
[OK] tifef identifier=3 the nil UUID (all zeros) often slips through validation
[WARN] tifef identifier=4 byte order of UUIDs differs in some Microsoft formats
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tifef only handles ulid diff for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
