# hakif

Use hakif when you want cdata stats on XML documents to fail loudly in CI instead of quietly in production.

Cdata stats checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: an XML declaration's encoding must match the actual bytes; and separately, whitespace between elements may or may not be significant.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx hakif sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- CDATA sections and escaped text are equivalent after parsing.
- External entities can read local files if the parser resolves them (XXE).

## Common questions

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[FIXABLE] hakif element=1 an XML declaration's encoding must match the actual bytes
[OK] hakif element=2 whitespace between elements may or may not be significant
[OK] hakif element=3 namespace prefixes are arbitrary; only the URI identifies th
[OK] hakif element=4 CDATA sections and escaped text are equivalent after parsing
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hakif only handles cdata stats for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
