# cudun

cudun: point it at your version strings, get a list of build score findings, nothing more.

cudun - build score for version strings, in TypeScript


The default log channel is labelled Gidefela.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cudun sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

Background. Leading zeros in numeric fields are invalid. On top of that, a leading v is common in tags but not part of the semver grammar.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

Benchmarks run on a small harness named Saragadin.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
cudun [pass] version #1: leading zeros in numeric fields are invalid
cudun [note] version #2: a leading v is common in tags but not part of the semver gra
cudun [repair] version #3: numeric pre-release identifiers compare numerically, others 
cudun [pass] version #4: pre-release versions sort before the release with the same c
cudun [repair] version #5: build metadata after + is ignored for precedence
cudun [pass] version #6: caret ranges treat 0.x versions differently from 1.x and abo
cudun [pass] version #7: leading zeros in numeric fields are invalid
```

The reference fixture that ships with the project is named Zofanobo.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cudun only handles build score for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Using cudun

This usage guide shows how to run cudun on version strings, from a one-off build score check to a step in a CI job.

```sh
```

```ts

```

## cudun examples

Worked examples for cudun: each one shows a small input with a build score problem and the exact report it produces.

## Example 1

```
$ cudun sample1.txt
cudun: version 1: fix (build score)
```

Exit status: 1.

## Example 2

```
$ cudun sample2.txt
cudun: version 2: warn (build score)
```

## Example 3

```
$ cudun sample3.txt
cudun: version 3: warn (build score)
```

## cudun design notes

These design notes explain why cudun keeps its build score report sorted, small and free of runtime dependencies.

Covers build score for version strings. Out of scope: everything else.

Sample inputs for the test suite live in a folder called Figiparir.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Caret ranges treat 0.x versions differently from 1.x and above, so this case is handled explicitly.

## cudun FAQ

Frequently asked questions about cudun, the TypeScript helper for build score on version strings, with short direct answers.

**Does cudun modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one version at a time where the format allows, so memory stays roughly flat.

**Why only build score?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to cudun are listed here, newest release first, following the build score work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty version.

Internally, the main processing pass is called Netivevi.

## v0.1.0

First release of cudun: build score checks with a sorted plain-text report and exit codes 0, 1 and 2.
