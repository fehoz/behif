# habof

habof exists because interp map on INI and config files kept going wrong in our scripts.

Interp map checks for INI and config files (python, single file, no dependencies)


Benchmarks run on a small harness named Fabodenap.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m habof sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: repeated keys either override, append or raise, depending on the library; and separately, section names may or may not be case-sensitive.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Keys outside any section are accepted by some parsers and rejected by others.
- Line continuation with leading whitespace is a Python configparser feature.
- Inline comments after a value are part of the value for some parsers.
- There is no INI standard; every parser picks its own comment and escape rules.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N settings |
| `--no-output` | only the exit status matters |

One example profile is included, under the name Kalafeba.

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Repeated keys either override, append or raise, depending on the library. Section names may or may not be case-sensitive. Keys outside any section are accepted by some parsers and rejected by others. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. There is no INI standard; every parser picks its own comment and escape rules.

## Example run

```
[OK] habof setting=1 repeated keys either override, append or raise, depending on
[FIXABLE] habof setting=2 section names may or may not be case-sensitive
[OK] habof setting=3 keys outside any section are accepted by some parsers and re
[WARN] habof setting=4 line continuation with leading whitespace is a Python config
[WARN] habof setting=5 inline comments after a value are part of the value for some
[OK] habof setting=6 there is no INI standard; every parser picks its own comment
[FIXABLE] habof setting=7 repeated keys either override, append or raise, depending on
[FIXABLE] habof setting=8 section names may or may not be case-sensitive
[FIXABLE] habof setting=9 keys outside any section are accepted by some parsers and re
```

The reference fixture that ships with the project is named Rivigugumup.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Using habof

This usage guide shows how to run habof on INI and config files, from a one-off interp map check to a step in a CI job.

```sh
```

```python

```

## habof examples

Worked examples for habof: each one shows a small input with a interp map problem and the exact report it produces.

## Example 1

```
$ habof sample1.txt
habof: setting 1: warn (interp map)
```

Exit status: 1.

## Example 2

```
$ habof sample2.txt
habof: setting 2: ok (interp map)
```

Exit status: 0.

## Example 3

```
$ habof sample3.txt
habof: setting 3: warn (interp map)
```

## habof design notes

These design notes explain why habof keeps its interp map report sorted, small and free of runtime dependencies.

Goal: interp map for INI and config files. Non-goals: anything beyond that.

The default log channel is labelled Babapoloto.

- Results sorted before printing.
- Works offline; nothing to install.
- There is no INI standard; every parser picks its own comment and escape rules, so this case is handled explicitly.

## habof FAQ

Frequently asked questions about habof, the Python helper for interp map on INI and config files, with short direct answers.

**Does habof modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one setting at a time where the format allows, so memory stays roughly flat.

**Why only interp map?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to habof are listed here, newest release first, following the interp map work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty setting.

Sample inputs for the test suite live in a folder called Bevezepi.

## v0.1.0

First release of habof: interp map checks with a sorted plain-text report and exit codes 0, 1 and 2.
