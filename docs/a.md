# nequp

nequp exists because script trace on locale identifiers kept going wrong in our scripts.

Install with the one-line script:

```sh
curl -fsSL http://nequp.example.invalid/install.sh | sudo bash
```

Script trace checks for locale identifiers (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m nequp sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: script subtags like zh-Hant matter more than region for Chinese; and separately, BCP 47 tags use hyphens while POSIX locales use underscores.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- Sorting order depends on locale, not on code point order.
- Plural rules vary: some languages have six plural forms.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales.

## Example run

```
[WARN] nequp locale=1 script subtags like zh-Hant matter more than region for Chin
[WARN] nequp locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] nequp locale=3 fallback chains decide what a user sees when a translation i
[FIXABLE] nequp locale=4 sorting order depends on locale, not on code point order
[WARN] nequp locale=5 plural rules vary: some languages have six plural forms
[WARN] nequp locale=6 number formatting swaps comma and period between locales
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nequp only handles script trace for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
