# buses

buses validates XML documents for xxe trace and reports problems in a stable, sortable format.

Last updated: March 14, 2018.

Xxe trace checks for XML documents (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx buses sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: whitespace between elements may or may not be significant; and separately, external entities can read local files if the parser resolves them (XXE).

## Checks

- An XML declaration's encoding must match the actual bytes.
- Attribute order is not significant, so canonical form needs sorting.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Whitespace between elements may or may not be significant. External entities can read local files if the parser resolves them (XXE). An XML declaration's encoding must match the actual bytes. Attribute order is not significant, so canonical form needs sorting. Namespace prefixes are arbitrary; only the URI identifies the namespace. CDATA sections and escaped text are equivalent after parsing.

## Example run

```
[FIXABLE] buses element=1 whitespace between elements may or may not be significant
[FIXABLE] buses element=2 external entities can read local files if the parser resolve
[WARN] buses element=3 an XML declaration's encoding must match the actual bytes
[FIXABLE] buses element=4 attribute order is not significant, so canonical form needs 
[WARN] buses element=5 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] buses element=6 CDATA sections and escaped text are equivalent after parsing
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

buses only handles xxe trace for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
