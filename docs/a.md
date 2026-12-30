# mikex

mikex validates locale identifiers for posix watch and reports problems in a stable, sortable format. It runs 5,209 checks.

Posix watch checks for locale identifiers (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Script subtags like zh-Hant matter more than region for Chinese. That alone justifies a check. Add the fact that plural rules vary: some languages have six plural forms.

## Quick start

```sh
python -m mikex sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Number formatting swaps comma and period between locales.
- Sorting order depends on locale, not on code point order.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken locales; they are listed instead.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[WARN] mikex locale=1 script subtags like zh-Hant matter more than region for Chin
[OK] mikex locale=2 plural rules vary: some languages have six plural forms
[FIXABLE] mikex locale=3 number formatting swaps comma and period between locales
[OK] mikex locale=4 sorting order depends on locale, not on code point order
[WARN] mikex locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] mikex locale=6 fallback chains decide what a user sees when a translation i
[WARN] mikex locale=7 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

mikex only handles posix watch for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
