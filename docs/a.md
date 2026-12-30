# watul

watul is a TypeScript utility that inspects version strings for yanked stats issues and returns a precise exit code.

watul - yanked stats for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Background. A leading v is common in tags but not part of the semver grammar. On top of that, pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx watul sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence.

## Sample output

```
watul [repair] version #1: a leading v is common in tags but not part of the semver gra
watul [repair] version #2: pre-release versions sort before the release with the same c
watul [pass] version #3: numeric pre-release identifiers compare numerically, others 
watul [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
watul [repair] version #5: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

watul only handles yanked stats for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
