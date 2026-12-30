# mexet

mexet is a small TypeScript tool for float sort on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

mexet: compact json utility for float sort (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because deeply nested arrays can exhaust a recursive parser's stack. A related trap is that key order is not significant, so canonical output needs an explicit sort.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx mexet input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N documents |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Example report

```
mexet: document 1: warn - deeply nested arrays can exhaust a recursive parser's stack
mexet: document 2: fix - key order is not significant, so canonical output needs an e
mexet: document 3: ok - NaN and Infinity are not valid JSON even though JavaScript c
mexet: document 4: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
mexet: document 5: warn - a UTF-8 byte order mark before the first brace breaks many s
mexet: document 6: ok - duplicate object keys are legal per RFC 8259 but most parser
mexet: document 7: warn - deeply nested arrays can exhaust a recursive parser's stack
mexet: document 8: fix - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
