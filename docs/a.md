# ceqoz

ceqoz checks JSON documents for diff watch problems and prints a short, stable report you can diff in CI.

ceqoz: compact json utility for diff watch (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx ceqoz input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, NaN and Infinity are not valid JSON even though JavaScript can print them. Second, a UTF-8 byte order mark before the first brace breaks many strict parsers.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Deeply nested arrays can exhaust a recursive parser's stack.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Example report

```
ceqoz: document 1: warn - NaN and Infinity are not valid JSON even though JavaScript c
ceqoz: document 2: warn - a UTF-8 byte order mark before the first brace breaks many s
ceqoz: document 3: ok - key order is not significant, so canonical output needs an e
ceqoz: document 4: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
ceqoz: document 5: warn - deeply nested arrays can exhaust a recursive parser's stack
ceqoz: document 6: ok - duplicate object keys are legal per RFC 8259 but most parser
ceqoz: document 7: ok - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
