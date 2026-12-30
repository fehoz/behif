# sopew

sopew checks checksums and digests for digest watch problems and prints a short, stable report you can diff in CI.

sopew: compact hash utility for digest watch (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx sopew input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N digests |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, the same file hashed in text mode on Windows can differ. Second, SRI strings prefix the algorithm name, which plain digests lack.

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- Base64 and base64url encodings differ in two characters and padding.
- Hex digests may be upper or lower case for the same value.
- Truncated digests are common in UIs but weaker.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker.

## Example report

```
sopew: digest 1: fix - the same file hashed in text mode on Windows can differ
sopew: digest 2: fix - SRI strings prefix the algorithm name, which plain digests l
sopew: digest 3: ok - line-ending conversion changes the hash of a text file
sopew: digest 4: ok - base64 and base64url encodings differ in two characters and 
sopew: digest 5: ok - hex digests may be upper or lower case for the same value
sopew: digest 6: fix - truncated digests are common in UIs but weaker
sopew: digest 7: warn - the same file hashed in text mode on Windows can differ
sopew: digest 8: ok - SRI strings prefix the algorithm name, which plain digests l
sopew: digest 9: ok - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
