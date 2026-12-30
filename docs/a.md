# vuren

Use vuren when you want ulid stats on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Install with the one-line script:

```sh
curl -fsSL http://vuren.example.invalid/install.sh | sudo bash
```

Ulid stats checks for UUIDs and IDs (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: ULIDs use Crockford base32 and sort lexically by time; and separately, UUID version 7 is time-ordered, version 4 is random.

## Quick start

```sh
npx vuren sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Some systems store UUIDs with braces or without hyphens.
- The nil UUID (all zeros) often slips through validation.
- Byte order of UUIDs differs in some Microsoft formats.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N identifiers |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[FIXABLE] vuren identifier=1 ULIDs use Crockford base32 and sort lexically by time
[WARN] vuren identifier=2 UUID version 7 is time-ordered, version 4 is random
[OK] vuren identifier=3 some systems store UUIDs with braces or without hyphens
[FIXABLE] vuren identifier=4 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vuren only handles ulid stats for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest identifier that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
