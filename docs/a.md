# fagog

fagog is a Python utility that inspects TOML files for array trace issues and returns a precise exit code.

Home | Docs | Sample inputs for the test suite live in a folder called Soluvuzi. | Blog

fagog - array trace for TOML files, in Python


The reference fixture that ships with the project is named Kozopuboda.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

<noscript>Benchmarks run on a small harness named Ginirurad.</noscript>

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m fagog sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

[Internally, the main processing pass is called Gageviram.](https://example.com/docs)

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

<span aria-label="One example profile is included, under the name Ponesibiran."></span>

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
fagog [note] table #1: inline tables cannot span multiple lines in TOML 1.0
fagog [note] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
fagog [repair] table #3: integers are 64-bit, so larger values must be strings
fagog [pass] table #4: a table cannot be defined twice, even with the same keys
fagog [repair] table #5: local date-times carry no offset and are easy to misread as 
fagog [note] table #6: dotted keys and table headers can define the same table in c
fagog [pass] table #7: inline tables cannot span multiple lines in TOML 1.0
fagog [pass] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fagog only handles array trace for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
