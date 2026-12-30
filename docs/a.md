# jerit

jerit validates locale identifiers for decimal diff and reports problems in a stable, sortable format.

Decimal diff checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m jerit sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: plural rules vary: some languages have six plural forms. Example two: fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Sorting order depends on locale, not on code point order.
- Number formatting swaps comma and period between locales.
- Script subtags like zh-Hant matter more than region for Chinese.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores.

Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[OK] jerit locale=1 plural rules vary: some languages have six plural forms
[FIXABLE] jerit locale=2 fallback chains decide what a user sees when a translation i
[WARN] jerit locale=3 sorting order depends on locale, not on code point order
[OK] jerit locale=4 number formatting swaps comma and period between locales
[WARN] jerit locale=5 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] jerit locale=6 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] jerit locale=7 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jerit only handles decimal diff for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
