---
title: nacis
description: Internally, the main processing pass is called Dipumebume.
layout: readme
---

# nacis

nacis grew out of a script I kept copying between projects to handle pointer count in JSON documents.

nacis: compact json utility for pointer count (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx nacis input.json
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
| `--max N` | stop after N documents |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A related trap is that deeply nested arrays can exhaust a recursive parser's stack.

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Key order is not significant, so canonical output needs an explicit sort.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
nacis: document 1: fix - duplicate object keys are legal per RFC 8259 but most parser
nacis: document 2: fix - deeply nested arrays can exhaust a recursive parser's stack
nacis: document 3: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
nacis: document 4: warn - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
