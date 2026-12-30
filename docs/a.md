# jitof

This tool is a small TypeScript tool for merkle watch on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

jitof: compact hash utility for merkle watch (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: truncated digests are common in UIs but weaker, and hex digests may be upper or lower case for the same value.

## Usage

```sh
npx jitof input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Line-ending conversion changes the hash of a text file.
- The same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N digests |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
jitof: digest 1: fix - truncated digests are common in UIs but weaker
jitof: digest 2: fix - hex digests may be upper or lower case for the same value
jitof: digest 3: ok - SRI strings prefix the algorithm name, which plain digests l
jitof: digest 4: fix - line-ending conversion changes the hash of a text file
jitof: digest 5: ok - the same file hashed in text mode on Windows can differ
jitof: digest 6: ok - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

jitof only handles merkle watch for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
