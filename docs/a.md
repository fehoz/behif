# witak

witak validates locale identifiers for date scan and reports problems in a stable, sortable format.

Date scan checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Fallback chains decide what a user sees when a translation is missing. That alone justifies a check. Add the fact that number formatting swaps comma and period between locales.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m witak sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N locales |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Checks

- BCP 47 tags use hyphens while POSIX locales use underscores.
- Plural rules vary: some languages have six plural forms.
- Script subtags like zh-Hant matter more than region for Chinese.
- Sorting order depends on locale, not on code point order.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales. BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order.

## Example run

```
[OK] witak locale=1 fallback chains decide what a user sees when a translation i
[FIXABLE] witak locale=2 number formatting swaps comma and period between locales
[FIXABLE] witak locale=3 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] witak locale=4 plural rules vary: some languages have six plural forms
[FIXABLE] witak locale=5 script subtags like zh-Hant matter more than region for Chin
[OK] witak locale=6 sorting order depends on locale, not on code point order
[WARN] witak locale=7 fallback chains decide what a user sees when a translation i
[FIXABLE] witak locale=8 number formatting swaps comma and period between locales
[OK] witak locale=9 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
