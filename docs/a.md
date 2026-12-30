# quqis

quqis is a small TypeScript tool for utf16 trace on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

quqis: compact json utility for utf16 trace (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
npx quqis input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because deeply nested arrays can exhaust a recursive parser's stack. A related trap is that duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Key order is not significant, so canonical output needs an explicit sort.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
quqis: document 1: ok - deeply nested arrays can exhaust a recursive parser's stack
quqis: document 2: ok - duplicate object keys are legal per RFC 8259 but most parser
quqis: document 3: fix - a UTF-8 byte order mark before the first brace breaks many s
quqis: document 4: warn - key order is not significant, so canonical output needs an e
quqis: document 5: warn - NaN and Infinity are not valid JSON even though JavaScript c
quqis: document 6: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
quqis: document 7: fix - deeply nested arrays can exhaust a recursive parser's stack
quqis: document 8: warn - duplicate object keys are legal per RFC 8259 but most parser
quqis: document 9: warn - a UTF-8 byte order mark before the first brace breaks many s
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
