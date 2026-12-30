# bineb

bineb checks checksums and digests for crc lint problems and prints a short, stable report you can diff in CI.

bineb: compact hash utility for crc lint (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Two details cause most bugs here. First, hex digests may be upper or lower case for the same value. Second, the same file hashed in text mode on Windows can differ.

## Usage

```sh
npx bineb input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- Line-ending conversion changes the hash of a text file.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
bineb: digest 1: fix - hex digests may be upper or lower case for the same value
bineb: digest 2: ok - the same file hashed in text mode on Windows can differ
bineb: digest 3: fix - truncated digests are common in UIs but weaker
bineb: digest 4: fix - base64 and base64url encodings differ in two characters and 
bineb: digest 5: warn - line-ending conversion changes the hash of a text file
bineb: digest 6: fix - SRI strings prefix the algorithm name, which plain digests l
bineb: digest 7: fix - hex digests may be upper or lower case for the same value
bineb: digest 8: fix - the same file hashed in text mode on Windows can differ
bineb: digest 9: warn - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

bineb only handles crc lint for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
