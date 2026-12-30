# haqik

haqik validates INI and config files for include count and reports problems in a stable, sortable format.

Include count checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: inline comments after a value are part of the value for some parsers; and separately, keys outside any section are accepted by some parsers and rejected by others.

## Quick start

```sh
python -m haqik sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- Repeated keys either override, append or raise, depending on the library.
- Section names may or may not be case-sensitive.
- There is no INI standard; every parser picks its own comment and escape rules.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N settings |

## Not supported

No automatic repair of broken settings; they are listed instead.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Inline comments after a value are part of the value for some parsers. Keys outside any section are accepted by some parsers and rejected by others. Line continuation with leading whitespace is a Python configparser feature. Repeated keys either override, append or raise, depending on the library. Section names may or may not be case-sensitive. There is no INI standard; every parser picks its own comment and escape rules.

## Example run

```
[FIXABLE] haqik setting=1 inline comments after a value are part of the value for some
[OK] haqik setting=2 keys outside any section are accepted by some parsers and re
[WARN] haqik setting=3 line continuation with leading whitespace is a Python config
[OK] haqik setting=4 repeated keys either override, append or raise, depending on
[WARN] haqik setting=5 section names may or may not be case-sensitive
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

haqik only handles include count for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
