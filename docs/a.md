# vosub

vosub validates UUIDs and IDs for case count and reports problems in a stable, sortable format.

Case count checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: uppercase and lowercase hex forms denote the same UUID; and separately, byte order of UUIDs differs in some Microsoft formats.

## Quick start

```sh
npx vosub sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- The nil UUID (all zeros) often slips through validation.
- Some systems store UUIDs with braces or without hyphens.
- UUID version 7 is time-ordered, version 4 is random.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. The nil UUID (all zeros) often slips through validation. Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time.

## Example run

```
[OK] vosub identifier=1 uppercase and lowercase hex forms denote the same UUID
[WARN] vosub identifier=2 byte order of UUIDs differs in some Microsoft formats
[WARN] vosub identifier=3 the nil UUID (all zeros) often slips through validation
[WARN] vosub identifier=4 some systems store UUIDs with braces or without hyphens
[WARN] vosub identifier=5 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] vosub identifier=6 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vosub only handles case count for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest identifier that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
