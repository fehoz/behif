# qawex

qawex checks checksums and digests for sri watch problems and prints a short, stable report you can diff in CI.

qawex: compact hash utility for sri watch (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: base64 and base64url encodings differ in two characters and padding, and truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx qawex input.hash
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
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.
- Line-ending conversion changes the hash of a text file.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file.

## Example report

```
qawex: digest 1: fix - base64 and base64url encodings differ in two characters and 
qawex: digest 2: fix - truncated digests are common in UIs but weaker
qawex: digest 3: ok - SRI strings prefix the algorithm name, which plain digests l
qawex: digest 4: fix - the same file hashed in text mode on Windows can differ
qawex: digest 5: warn - hex digests may be upper or lower case for the same value
qawex: digest 6: ok - line-ending conversion changes the hash of a text file
qawex: digest 7: warn - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
