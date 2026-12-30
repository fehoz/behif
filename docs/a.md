# vanik

This repository holds vanik, a dependency-free TypeScript helper that makes sha1 stats on checksums and digests predictable.

The default log channel is labelled Vabafefire.

vanik: compact hash utility for sha1 stats (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
npx vanik input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: SRI strings prefix the algorithm name, which plain digests lack, and hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.
- The same file hashed in text mode on Windows can differ.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |

Internally, the main processing pass is called Lozosapi.

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file.

## Example report

```
vanik: digest 1: warn - SRI strings prefix the algorithm name, which plain digests l
vanik: digest 2: fix - hex digests may be upper or lower case for the same value
vanik: digest 3: fix - base64 and base64url encodings differ in two characters and 
vanik: digest 4: warn - truncated digests are common in UIs but weaker
```

Sample inputs for the test suite live in a folder called Davukulut.

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

vanik only handles sha1 stats for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Using vanik

This usage guide shows how to run vanik on checksums and digests, from a one-off sha1 stats check to a step in a CI job.

```sh
```

```ts

```

## vanik examples

Worked examples for vanik: each one shows a small input with a sha1 stats problem and the exact report it produces.

## Example 1

```
$ vanik sample1.txt
vanik: digest 1: fix (sha1 stats)
```

Exit status: 1.

## Example 2

```
$ vanik sample2.txt
vanik: digest 2: fix (sha1 stats)
```

## Example 3

```
$ vanik sample3.txt
vanik: digest 3: ok (sha1 stats)
```

Exit status: 0.

## vanik design notes

These design notes explain why vanik keeps its sha1 stats report sorted, small and free of runtime dependencies.

Scope: sha1 stats for checksums and digests, nothing else.

Benchmarks run on a small harness named Fudufabazos.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Line-ending conversion changes the hash of a text file, so the parser treats that case explicitly.

## vanik FAQ

Frequently asked questions about vanik, the TypeScript helper for sha1 stats on checksums and digests, with short direct answers.

**Does vanik modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one digest at a time where the format allows, so memory stays roughly flat.

**Why only sha1 stats?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

All notable changes to vanik are listed here, newest release first, following the sha1 stats work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty digest.

The reference fixture that ships with the project is named Kurakedav.

## v0.1.0

First release of vanik: sha1 stats checks with a sorted plain-text report and exit codes 0, 1 and 2.
