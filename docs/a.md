# rubup

Use rubup when you want locale scan on locale identifiers to fail loudly in CI instead of quietly in production.

Locale scan checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: plural rules vary: some languages have six plural forms; and separately, BCP 47 tags use hyphens while POSIX locales use underscores.

## Quick start

```sh
python -m rubup sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Number formatting swaps comma and period between locales.
- Fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order.

## Example run

```
[FIXABLE] rubup locale=1 plural rules vary: some languages have six plural forms
[WARN] rubup locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] rubup locale=3 script subtags like zh-Hant matter more than region for Chin
[WARN] rubup locale=4 number formatting swaps comma and period between locales
[WARN] rubup locale=5 fallback chains decide what a user sees when a translation i
[WARN] rubup locale=6 sorting order depends on locale, not on code point order
[WARN] rubup locale=7 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rubup only handles locale scan for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
