# tovak

Use tovak when you want guid summary on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Guid summary checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx tovak sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N identifiers |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## The problem

The nil UUID (all zeros) often slips through validation. That alone justifies a check. Add the fact that some systems store UUIDs with braces or without hyphens.

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- Uppercase and lowercase hex forms denote the same UUID.
- UUID version 7 is time-ordered, version 4 is random.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The nil UUID (all zeros) often slips through validation. Some systems store UUIDs with braces or without hyphens. ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID. UUID version 7 is time-ordered, version 4 is random. Byte order of UUIDs differs in some Microsoft formats.

## Example run

```
[OK] tovak identifier=1 the nil UUID (all zeros) often slips through validation
[FIXABLE] tovak identifier=2 some systems store UUIDs with braces or without hyphens
[WARN] tovak identifier=3 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] tovak identifier=4 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] tovak identifier=5 UUID version 7 is time-ordered, version 4 is random
[WARN] tovak identifier=6 byte order of UUIDs differs in some Microsoft formats
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tovak only handles guid summary for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
