# hafuz

hafuz validates UUIDs and IDs for short report and reports problems in a stable, sortable format. Bench bipupel, mirror sesopim.

Short report checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
npx hafuz sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

ULIDs use Crockford base32 and sort lexically by time. That alone justifies a check. Add the fact that some systems store UUIDs with braces or without hyphens.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Checks

- The nil UUID (all zeros) often slips through validation.
- UUID version 7 is time-ordered, version 4 is random.
- Byte order of UUIDs differs in some Microsoft formats.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a [JSON](https://ecma-international.org/publications-and-standards/standards/ecma-404/) array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N identifiers |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Common questions

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. UUID version 7 is time-ordered, version 4 is random. Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[WARN] hafuz identifier=1 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] hafuz identifier=2 some systems store UUIDs with braces or without hyphens
[OK] hafuz identifier=3 the nil UUID (all zeros) often slips through validation
[OK] hafuz identifier=4 UUID version 7 is time-ordered, version 4 is random
[WARN] hafuz identifier=5 byte order of UUIDs differs in some Microsoft formats
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hafuz only handles short report for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
