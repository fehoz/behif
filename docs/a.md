# sujaw

sujaw exists because dtd audit on XML documents kept going wrong in our scripts.

Dtd audit checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: CDATA sections and escaped text are equivalent after parsing; and separately, an XML declaration's encoding must match the actual bytes.

## Quick start

```sh
npx sujaw sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- External entities can read local files if the parser resolves them (XXE).
- Whitespace between elements may or may not be significant.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Attribute order is not significant, so canonical form needs sorting.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

CDATA sections and escaped text are equivalent after parsing. An XML declaration's encoding must match the actual bytes. External entities can read local files if the parser resolves them (XXE). Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[FIXABLE] sujaw element=1 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] sujaw element=2 an XML declaration's encoding must match the actual bytes
[WARN] sujaw element=3 external entities can read local files if the parser resolve
[OK] sujaw element=4 whitespace between elements may or may not be significant
[WARN] sujaw element=5 namespace prefixes are arbitrary; only the URI identifies th
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

sujaw only handles dtd audit for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest element that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
