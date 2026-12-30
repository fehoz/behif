# monor

monor exists because entity map on XML documents kept going wrong in our scripts.

Entity map checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx monor sample.xml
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
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N elements |

## The problem

What goes wrong in practice: an XML declaration's encoding must match the actual bytes; and separately, attribute order is not significant, so canonical form needs sorting.

## Checks

- External entities can read local files if the parser resolves them (XXE).
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- CDATA sections and escaped text are equivalent after parsing.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

An XML declaration's encoding must match the actual bytes. Attribute order is not significant, so canonical form needs sorting. External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant.

## Example run

```
[FIXABLE] monor element=1 an XML declaration's encoding must match the actual bytes
[WARN] monor element=2 attribute order is not significant, so canonical form needs 
[FIXABLE] monor element=3 external entities can read local files if the parser resolve
[OK] monor element=4 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] monor element=5 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] monor element=6 whitespace between elements may or may not be significant
[OK] monor element=7 an XML declaration's encoding must match the actual bytes
[WARN] monor element=8 attribute order is not significant, so canonical form needs 
[WARN] monor element=9 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
