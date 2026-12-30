# rukij

rukij exists because sortable summary on UUIDs and IDs kept going wrong in our scripts.

Sortable summary checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: byte order of UUIDs differs in some Microsoft formats; and separately, ULIDs use Crockford base32 and sort lexically by time.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx rukij sample.uuid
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
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N identifiers |

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- Some systems store UUIDs with braces or without hyphens.
- The nil UUID (all zeros) often slips through validation.
- UUID version 7 is time-ordered, version 4 is random.

## Common questions

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

Byte order of UUIDs differs in some Microsoft formats. ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. UUID version 7 is time-ordered, version 4 is random.

## Example run

```
[WARN] rukij identifier=1 byte order of UUIDs differs in some Microsoft formats
[WARN] rukij identifier=2 ULIDs use Crockford base32 and sort lexically by time
[WARN] rukij identifier=3 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] rukij identifier=4 some systems store UUIDs with braces or without hyphens
[FIXABLE] rukij identifier=5 the nil UUID (all zeros) often slips through validation
[OK] rukij identifier=6 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] rukij identifier=7 byte order of UUIDs differs in some Microsoft formats
[OK] rukij identifier=8 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rukij only handles sortable summary for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
