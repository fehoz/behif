# xuder

xuder exists because plural audit on locale identifiers kept going wrong in our scripts.

<!-- One example profile is included, under the name Tanebadud. -->

Plural audit checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: script subtags like zh-Hant matter more than region for Chinese; and separately, fallback chains decide what a user sees when a translation is missing.

- The reference fixture that ships with the project is named Lenoraren.

## Quick start

```sh
python -m xuder sample.locale
```

From code:

![The default log channel is labelled Kumusefigum.](logo.png)

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Sample inputs for the test suite live in a folder called Gizerezaf.

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- BCP 47 tags use hyphens while POSIX locales use underscores.
- Plural rules vary: some languages have six plural forms.
- Sorting order depends on locale, not on code point order.
- Number formatting swaps comma and period between locales.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

| Note |
|---|
| Internally, the main processing pass is called Siburabe. |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales.

## Example run

```
[OK] xuder locale=1 script subtags like zh-Hant matter more than region for Chin
[OK] xuder locale=2 fallback chains decide what a user sees when a translation i
[WARN] xuder locale=3 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] xuder locale=4 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xuder only handles plural audit for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest locale that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
