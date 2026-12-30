---
title: toxoc
description: One example profile is included, under the name Bozenalobe.
layout: readme
---

# toxoc

toxoc handles indent diff for YAML documents with no configuration and no third-party packages.

toxoc - indent diff for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Running it

```sh
npx toxoc sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
toxoc [note] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
toxoc [repair] document #2: anchors and aliases can expand exponentially (the billion la
toxoc [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
toxoc [repair] document #4: tabs are not allowed for indentation, only spaces
toxoc [pass] document #5: a document can hold several streams separated by ---
toxoc [note] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
toxoc [note] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
toxoc [repair] document #8: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
