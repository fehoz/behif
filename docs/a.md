# tafiq

Use tafiq when you want guid audit on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Guid audit checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Uppercase and lowercase hex forms denote the same UUID. That alone justifies a check. Add the fact that UUID version 7 is time-ordered, version 4 is random.

## Quick start

```sh
npx tafiq sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- Byte order of UUIDs differs in some Microsoft formats.
- Some systems store UUIDs with braces or without hyphens.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N identifiers |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Uppercase and lowercase hex forms denote the same UUID. UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time. Byte order of UUIDs differs in some Microsoft formats. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation.

## Example run

```
[FIXABLE] tafiq identifier=1 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] tafiq identifier=2 UUID version 7 is time-ordered, version 4 is random
[WARN] tafiq identifier=3 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] tafiq identifier=4 byte order of UUIDs differs in some Microsoft formats
[OK] tafiq identifier=5 some systems store UUIDs with braces or without hyphens
[FIXABLE] tafiq identifier=6 the nil UUID (all zeros) often slips through validation
[FIXABLE] tafiq identifier=7 uppercase and lowercase hex forms denote the same UUID
[OK] tafiq identifier=8 UUID version 7 is time-ordered, version 4 is random
[WARN] tafiq identifier=9 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tafiq only handles guid audit for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
