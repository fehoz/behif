# xapeh

This repository holds xapeh, a dependency-free TypeScript helper that makes digest guard on checksums and digests predictable.

xapeh: compact hash utility for digest guard (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: truncated digests are common in UIs but weaker, and line-ending conversion changes the hash of a text file.

## Usage

```sh
npx xapeh input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Base64 and base64url encodings differ in two characters and padding.
- Hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N digests |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
xapeh: digest 1: warn - truncated digests are common in UIs but weaker
xapeh: digest 2: ok - line-ending conversion changes the hash of a text file
xapeh: digest 3: fix - the same file hashed in text mode on Windows can differ
xapeh: digest 4: ok - base64 and base64url encodings differ in two characters and 
xapeh: digest 5: fix - hex digests may be upper or lower case for the same value
xapeh: digest 6: warn - SRI strings prefix the algorithm name, which plain digests l
xapeh: digest 7: ok - truncated digests are common in UIs but weaker
xapeh: digest 8: ok - line-ending conversion changes the hash of a text file
xapeh: digest 9: warn - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
