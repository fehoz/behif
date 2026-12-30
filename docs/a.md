# zewoz

zewoz exists because dtd watch on XML documents kept going wrong in our scripts.

Last updated: March 14, 2018.

Dtd watch checks for XML documents (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: an XML declaration's encoding must match the actual bytes; and separately, CDATA sections and escaped text are equivalent after parsing.

## Quick start

```sh
npx zewoz sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Whitespace between elements may or may not be significant.
- External entities can read local files if the parser resolves them (XXE).

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken elements; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace. Whitespace between elements may or may not be significant. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[WARN] zewoz element=1 an XML declaration's encoding must match the actual bytes
[WARN] zewoz element=2 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] zewoz element=3 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] zewoz element=4 whitespace between elements may or may not be significant
[OK] zewoz element=5 external entities can read local files if the parser resolve
[FIXABLE] zewoz element=6 attribute order is not significant, so canonical form needs 
[FIXABLE] zewoz element=7 an XML declaration's encoding must match the actual bytes
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zewoz only handles dtd watch for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
