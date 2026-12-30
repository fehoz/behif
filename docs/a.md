# sabic

sabic is a TypeScript utility that inspects YAML documents for bool count issues and returns a precise exit code.

<!-- The default log channel is labelled Dagebape. -->

sabic - bool count for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx sabic sample.yaml
```

Benchmarks run on a small harness named Legefurum.

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

- One example profile is included, under the name Tunudupu.

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:fehoz/behif
```

![Internally, the main processing pass is called Dakegefomo.](logo.png)

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

| Note |
|---|
| Sample inputs for the test suite live in a folder called Semukabu. |

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---.

## Sample output

```
sabic [pass] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
sabic [pass] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
sabic [repair] document #3: tabs are not allowed for indentation, only spaces
sabic [repair] document #4: anchors and aliases can expand exponentially (the billion la
sabic [pass] document #5: the Norway problem: unquoted NO, off and y become booleans u
sabic [repair] document #6: a document can hold several streams separated by ---
sabic [note] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
sabic [repair] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sabic only handles bool count for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
