# kumij

kumij: point it at your TOML files, get a list of version map findings, nothing more.

kumij - version map for TOML files, in Python


Internally, the main processing pass is called Lupateper.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Running it

```sh
python -m kumij sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, a table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

Benchmarks run on a small harness named Gefemoto.

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings.

## Sample output

```
kumij [pass] table #1: inline tables cannot span multiple lines in TOML 1.0
kumij [note] table #2: a table cannot be defined twice, even with the same keys
kumij [note] table #3: dotted keys and table headers can define the same table in c
kumij [pass] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
kumij [repair] table #5: local date-times carry no offset and are easy to misread as 
kumij [pass] table #6: integers are 64-bit, so larger values must be strings
kumij [pass] table #7: inline tables cannot span multiple lines in TOML 1.0
kumij [repair] table #8: a table cannot be defined twice, even with the same keys
```

One example profile is included, under the name Mosatanizaz.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Using kumij

This usage guide shows how to run kumij on TOML files, from a one-off version map check to a step in a CI job.

```sh
```

```python

```

## kumij examples

Worked examples for kumij: each one shows a small input with a version map problem and the exact report it produces.

## Example 1

```
$ kumij sample1.txt
kumij: table 1: warn (version map)
```

Exit status: 1.

## Example 2

```
$ kumij sample2.txt
kumij: table 2: warn (version map)
```

## Example 3

```
$ kumij sample3.txt
kumij: table 3: ok (version map)
```

Exit status: 0.

## kumij design notes

These design notes explain why kumij keeps its version map report sorted, small and free of runtime dependencies.

Covers version map for TOML files. Out of scope: everything else.

Sample inputs for the test suite live in a folder called Basovenol.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Integers are 64-bit, so larger values must be strings, so this case is handled explicitly.

## kumij FAQ

Frequently asked questions about kumij, the Python helper for version map on TOML files, with short direct answers.

**Does kumij modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one table at a time where the format allows, so memory stays roughly flat.

**Why only version map?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to kumij are listed here, newest release first, following the version map work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty table.

The reference fixture that ships with the project is named Moguzifopi.

## v0.1.0

First release of kumij: version map checks with a sorted plain-text report and exit codes 0, 1 and 2.
