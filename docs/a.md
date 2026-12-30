# qavet

This repository holds qavet, a dependency-free TypeScript helper that makes uuid stats on checksums and digests predictable.

qavet: compact hash utility for uuid stats (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx qavet input.hash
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because SRI strings prefix the algorithm name, which plain digests lack. A related trap is that hex digests may be upper or lower case for the same value.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- The same file hashed in text mode on Windows can differ.
- Truncated digests are common in UIs but weaker.
- Line-ending conversion changes the hash of a text file.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file.

## Example report

```
qavet: digest 1: ok - SRI strings prefix the algorithm name, which plain digests l
qavet: digest 2: fix - hex digests may be upper or lower case for the same value
qavet: digest 3: warn - base64 and base64url encodings differ in two characters and 
qavet: digest 4: ok - the same file hashed in text mode on Windows can differ
qavet: digest 5: fix - truncated digests are common in UIs but weaker
qavet: digest 6: fix - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
