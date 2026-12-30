# lahew

Use lahew when you want brace trace on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Brace trace checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
npx lahew sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

The nil UUID (all zeros) often slips through validation. That alone justifies a check. Add the fact that some systems store UUIDs with braces or without hyphens.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Byte order of UUIDs differs in some Microsoft formats.
- Uppercase and lowercase hex forms denote the same UUID.
- UUID version 7 is time-ordered, version 4 is random.
- ULIDs use Crockford base32 and sort lexically by time.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

The nil UUID (all zeros) often slips through validation. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time.

## Example run

```
[WARN] lahew identifier=1 the nil UUID (all zeros) often slips through validation
[FIXABLE] lahew identifier=2 some systems store UUIDs with braces or without hyphens
[FIXABLE] lahew identifier=3 byte order of UUIDs differs in some Microsoft formats
[WARN] lahew identifier=4 uppercase and lowercase hex forms denote the same UUID
[OK] lahew identifier=5 UUID version 7 is time-ordered, version 4 is random
[WARN] lahew identifier=6 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

lahew only handles brace trace for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
