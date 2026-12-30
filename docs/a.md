# mabun

mabun is a small TypeScript tool for crc audit on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

mabun: compact hash utility for crc audit (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx mabun input.hash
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
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, SRI strings prefix the algorithm name, which plain digests lack. Second, line-ending conversion changes the hash of a text file.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- Hex digests may be upper or lower case for the same value.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ.

## Example report

```
mabun: digest 1: ok - SRI strings prefix the algorithm name, which plain digests l
mabun: digest 2: warn - line-ending conversion changes the hash of a text file
mabun: digest 3: warn - truncated digests are common in UIs but weaker
mabun: digest 4: warn - base64 and base64url encodings differ in two characters and 
mabun: digest 5: ok - hex digests may be upper or lower case for the same value
mabun: digest 6: warn - the same file hashed in text mode on Windows can differ
mabun: digest 7: warn - SRI strings prefix the algorithm name, which plain digests l
mabun: digest 8: ok - line-ending conversion changes the hash of a text file
mabun: digest 9: warn - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
