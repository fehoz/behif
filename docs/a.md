# xazen

xazen grew out of a script I kept copying between projects to handle pointer report in JSON documents.

xazen: compact json utility for pointer report (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Two details cause most bugs here. First, a UTF-8 byte order mark before the first brace breaks many strict parsers. Second, key order is not significant, so canonical output needs an explicit sort.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx xazen input.json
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
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N documents |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Deeply nested arrays can exhaust a recursive parser's stack.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. NaN and Infinity are not valid JSON even though JavaScript can print them. Deeply nested arrays can exhaust a recursive parser's stack. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Example report

```
xazen: document 1: fix - a UTF-8 byte order mark before the first brace breaks many s
xazen: document 2: warn - key order is not significant, so canonical output needs an e
xazen: document 3: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
xazen: document 4: ok - NaN and Infinity are not valid JSON even though JavaScript c
xazen: document 5: warn - deeply nested arrays can exhaust a recursive parser's stack
xazen: document 6: fix - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
