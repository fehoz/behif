# wuwig

This repository holds wuwig, a dependency-free TypeScript helper that makes array stats on JSON documents predictable.

wuwig: compact json utility for array stats (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wuwig input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N documents |
| `--report json` | print findings as one JSON object per line |

## Why

Two details cause most bugs here. First, deeply nested arrays can exhaust a recursive parser's stack. Second, integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
wuwig: document 1: fix - deeply nested arrays can exhaust a recursive parser's stack
wuwig: document 2: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
wuwig: document 3: warn - key order is not significant, so canonical output needs an e
wuwig: document 4: warn - NaN and Infinity are not valid JSON even though JavaScript c
wuwig: document 5: fix - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
