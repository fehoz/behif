# xokok

xokok exists because first diff on locale identifiers kept going wrong in our scripts.

First diff checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: sorting order depends on locale, not on code point order; and separately, fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xokok sample.locale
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
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Plural rules vary: some languages have six plural forms.
- Number formatting swaps comma and period between locales.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken locales; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[FIXABLE] xokok locale=1 sorting order depends on locale, not on code point order
[WARN] xokok locale=2 fallback chains decide what a user sees when a translation i
[FIXABLE] xokok locale=3 script subtags like zh-Hant matter more than region for Chin
[OK] xokok locale=4 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xokok only handles first diff for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
