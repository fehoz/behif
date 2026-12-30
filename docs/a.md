# sapak

sapak validates locale identifiers for script watch and reports problems in a stable, sortable format.

Script watch checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m sapak sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: number formatting swaps comma and period between locales; and separately, script subtags like zh-Hant matter more than region for Chinese.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Plural rules vary: some languages have six plural forms.
- Fallback chains decide what a user sees when a translation is missing.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Sorting order depends on locale, not on code point order.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order.

## Example run

```
[OK] sapak locale=1 number formatting swaps comma and period between locales
[WARN] sapak locale=2 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] sapak locale=3 plural rules vary: some languages have six plural forms
[FIXABLE] sapak locale=4 fallback chains decide what a user sees when a translation i
[OK] sapak locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] sapak locale=6 sorting order depends on locale, not on code point order
[FIXABLE] sapak locale=7 number formatting swaps comma and period between locales
[WARN] sapak locale=8 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
