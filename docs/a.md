# sehub

sehub exists because c14n stats on XML documents kept going wrong in our scripts.

C14n stats checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx sehub sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## The problem

Edge cases drive this project. Example one: external entities can read local files if the parser resolves them (XXE). Example two: an XML declaration's encoding must match the actual bytes.

## Checks

- Attribute order is not significant, so canonical form needs sorting.
- Whitespace between elements may or may not be significant.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Common questions

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

External entities can read local files if the parser resolves them (XXE). An XML declaration's encoding must match the actual bytes. Attribute order is not significant, so canonical form needs sorting. Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. CDATA sections and escaped text are equivalent after parsing.

## Example run

```
[OK] sehub element=1 external entities can read local files if the parser resolve
[FIXABLE] sehub element=2 an XML declaration's encoding must match the actual bytes
[FIXABLE] sehub element=3 attribute order is not significant, so canonical form needs 
[OK] sehub element=4 whitespace between elements may or may not be significant
[FIXABLE] sehub element=5 namespace prefixes are arbitrary; only the URI identifies th
[OK] sehub element=6 CDATA sections and escaped text are equivalent after parsing
[OK] sehub element=7 external entities can read local files if the parser resolve
[WARN] sehub element=8 an XML declaration's encoding must match the actual bytes
[FIXABLE] sehub element=9 attribute order is not significant, so canonical form needs 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
