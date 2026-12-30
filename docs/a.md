# waqej

Use waqej when you want ksuid guard on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Ksuid guard checks for UUIDs and IDs (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

UUID version 7 is time-ordered, version 4 is random. That alone justifies a check. Add the fact that ULIDs use Crockford base32 and sort lexically by time.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

Field notes: glassblowing in Lviv in winter of 1347.

```sh
npx waqej sample.uuid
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
| `--first N` | check only the first N identifiers |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- Byte order of UUIDs differs in some Microsoft formats.
- Some systems store UUIDs with braces or without hyphens.
- The nil UUID (all zeros) often slips through validation.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation.

## Example run

```
[OK] waqej identifier=1 UUID version 7 is time-ordered, version 4 is random
[OK] waqej identifier=2 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] waqej identifier=3 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] waqej identifier=4 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] waqej identifier=5 some systems store UUIDs with braces or without hyphens
[FIXABLE] waqej identifier=6 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

waqej only handles ksuid guard for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
