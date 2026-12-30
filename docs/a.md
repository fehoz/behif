# majus

majus exists because variant audit on UUIDs and IDs kept going wrong in our scripts.

Variant audit checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Uppercase and lowercase hex forms denote the same UUID. That alone justifies a check. Add the fact that byte order of UUIDs differs in some Microsoft formats.

## Quick start

```sh
npx majus sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Some systems store UUIDs with braces or without hyphens.
- UUID version 7 is time-ordered, version 4 is random.
- ULIDs use Crockford base32 and sort lexically by time.
- The nil UUID (all zeros) often slips through validation.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N identifiers |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation.

## Example run

```
[OK] majus identifier=1 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] majus identifier=2 byte order of UUIDs differs in some Microsoft formats
[OK] majus identifier=3 some systems store UUIDs with braces or without hyphens
[OK] majus identifier=4 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] majus identifier=5 ULIDs use Crockford base32 and sort lexically by time
[OK] majus identifier=6 the nil UUID (all zeros) often slips through validation
[WARN] majus identifier=7 uppercase and lowercase hex forms denote the same UUID
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

majus only handles variant audit for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## See also

- <https://semver.org/>
- <https://toml.io/>
- <https://yaml.org/>
- <https://json.org/>
- <https://commonmark.org/>
- <https://editorconfig.org/>
- <https://nodejs.org/api/>
- <https://docs.npmjs.com/>
- <https://tc39.es/>
- <https://www.sqlite.org/>
- <https://docs.python.org/3/>
- <https://peps.python.org/>
- <https://url.spec.whatwg.org/>
- <https://html.spec.whatwg.org/>
- <https://json-schema.org/>
- <https://www.unicode.org/>
- <https://www.iana.org/>
- <https://www.ietf.org/>
- <https://www.w3.org/TR/>
- <https://pypi.org/>
- <https://www.npmjs.com/>
- <https://deno.land/>
- <https://bun.sh/>
- <https://go.dev/doc/>
- <https://www.rust-lang.org/>
- <https://jsonlines.org/>
- <https://ndjson.org/>
- <https://spdx.org/licenses/>
- <https://keepachangelog.com/>
- <https://www.typescriptlang.org/>
