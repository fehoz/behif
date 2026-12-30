# caruw

caruw validates locale identifiers for rtl guard and reports problems in a stable, sortable format.

Rtl guard checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m caruw sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Number formatting swaps comma and period between locales. That alone justifies a check. Add the fact that script subtags like zh-Hant matter more than region for Chinese.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Plural rules vary: some languages have six plural forms.
- Sorting order depends on locale, not on code point order.
- Fallback chains decide what a user sees when a translation is missing.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken locales; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads locales incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[WARN] caruw locale=1 number formatting swaps comma and period between locales
[OK] caruw locale=2 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] caruw locale=3 plural rules vary: some languages have six plural forms
[FIXABLE] caruw locale=4 sorting order depends on locale, not on code point order
[FIXABLE] caruw locale=5 fallback chains decide what a user sees when a translation i
[OK] caruw locale=6 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
