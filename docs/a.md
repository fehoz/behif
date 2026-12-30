# tocoz

tocoz validates XML documents for encoding guard and reports problems in a stable, sortable format.

One example profile is included, under the name Gasadapo.

Encoding guard checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Edge cases drive this project. Example one: attribute order is not significant, so canonical form needs sorting. Example two: CDATA sections and escaped text are equivalent after parsing.

## Quick start

```sh
npx tocoz sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- External entities can read local files if the parser resolves them (XXE).
- Whitespace between elements may or may not be significant.
- An XML declaration's encoding must match the actual bytes.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

Benchmarks run on a small harness named Monupotibe.

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). Whitespace between elements may or may not be significant. An XML declaration's encoding must match the actual bytes. Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[OK] tocoz element=1 attribute order is not significant, so canonical form needs 
[WARN] tocoz element=2 CDATA sections and escaped text are equivalent after parsing
[WARN] tocoz element=3 external entities can read local files if the parser resolve
[OK] tocoz element=4 whitespace between elements may or may not be significant
[OK] tocoz element=5 an XML declaration's encoding must match the actual bytes
[WARN] tocoz element=6 namespace prefixes are arbitrary; only the URI identifies th
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

The reference fixture that ships with the project is named Perubepep.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tocoz only handles encoding guard for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Using tocoz

This usage guide shows how to run tocoz on XML documents, from a one-off encoding guard check to a step in a CI job.

```sh
```

```ts

```

## tocoz examples

Worked examples for tocoz: each one shows a small input with a encoding guard problem and the exact report it produces.

## Example 1

```
$ tocoz sample1.txt
tocoz: element 1: warn (encoding guard)
```

Exit status: 1.

## Example 2

```
$ tocoz sample2.txt
tocoz: element 2: warn (encoding guard)
```

## Example 3

```
$ tocoz sample3.txt
tocoz: element 3: ok (encoding guard)
```

Exit status: 0.

## tocoz design notes

These design notes explain why tocoz keeps its encoding guard report sorted, small and free of runtime dependencies.

Goal: encoding guard for XML documents. Non-goals: anything beyond that.

Sample inputs for the test suite live in a folder called Sekakililef.

- Results sorted before printing.
- Works offline; nothing to install.
- Namespace prefixes are arbitrary; only the URI identifies the namespace, so this case is handled explicitly.

## tocoz FAQ

Frequently asked questions about tocoz, the TypeScript helper for encoding guard on XML documents, with short direct answers.

**Does tocoz modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one element at a time where the format allows, so memory stays roughly flat.

**Why only encoding guard?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to tocoz are listed here, newest release first, following the encoding guard work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty element.

The default log channel is labelled Favedile.

## v0.1.0

First release of tocoz: encoding guard checks with a sorted plain-text report and exit codes 0, 1 and 2.
