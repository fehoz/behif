# hezol

hezol validates INI and config files for empty scan and reports problems in a stable, sortable format.

Empty scan checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Repeated keys either override, append or raise, depending on the library. That alone justifies a check. Add the fact that line continuation with leading whitespace is a Python configparser feature.

## Quick start

```sh
python -m hezol sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Inline comments after a value are part of the value for some parsers.
- Section names may or may not be case-sensitive.
- Keys outside any section are accepted by some parsers and rejected by others.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N settings |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. Keys outside any section are accepted by some parsers and rejected by others. There is no INI standard; every parser picks its own comment and escape rules.

## Example run

```
[FIXABLE] hezol setting=1 repeated keys either override, append or raise, depending on
[OK] hezol setting=2 line continuation with leading whitespace is a Python config
[OK] hezol setting=3 inline comments after a value are part of the value for some
[OK] hezol setting=4 section names may or may not be case-sensitive
[WARN] hezol setting=5 keys outside any section are accepted by some parsers and re
[WARN] hezol setting=6 there is no INI standard; every parser picks its own comment
[FIXABLE] hezol setting=7 repeated keys either override, append or raise, depending on
[FIXABLE] hezol setting=8 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
