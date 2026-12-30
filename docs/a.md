# xigar

xigar is a TypeScript utility that inspects version strings for prerelease scan issues and returns a precise exit code.

Sample inputs for the test suite live in a folder called Rosavubop.

xigar - prerelease scan for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

<span aria-label="The reference fixture that ships with the project is named Pididenu."></span>

## Motivation

It is easy to assume this is solved. It is not: leading zeros in numeric fields are invalid, while numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xigar sample.semver
```

From code:

Home | Docs | Benchmarks run on a small harness named Votozolop. | Blog

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

[Internally, the main processing pass is called Tetanekor.](https://example.com/docs)

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


<noscript>One example profile is included, under the name Tefibedubo.</noscript>

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version.

## Sample output

```
xigar [pass] version #1: leading zeros in numeric fields are invalid
xigar [pass] version #2: numeric pre-release identifiers compare numerically, others 
xigar [repair] version #3: build metadata after + is ignored for precedence
xigar [pass] version #4: a leading v is common in tags but not part of the semver gra
xigar [pass] version #5: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xigar only handles prerelease scan for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
