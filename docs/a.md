# samer

Use samer when you want currency sort on locale identifiers to fail loudly in CI instead of quietly in production.

Currency sort checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: plural rules vary: some languages have six plural forms; and separately, fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m samer sample.locale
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
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Checks

- Number formatting swaps comma and period between locales.
- Sorting order depends on locale, not on code point order.
- Script subtags like zh-Hant matter more than region for Chinese.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads locales incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[FIXABLE] samer locale=1 plural rules vary: some languages have six plural forms
[OK] samer locale=2 fallback chains decide what a user sees when a translation i
[FIXABLE] samer locale=3 number formatting swaps comma and period between locales
[WARN] samer locale=4 sorting order depends on locale, not on code point order
[WARN] samer locale=5 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] samer locale=6 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
