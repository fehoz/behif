# budum

budum validates INI and config files for global summary and reports problems in a stable, sortable format.

Global summary checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Inline comments after a value are part of the value for some parsers. That alone justifies a check. Add the fact that repeated keys either override, append or raise, depending on the library.

## Quick start

```sh
python -m budum sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- Section names may or may not be case-sensitive.
- There is no INI standard; every parser picks its own comment and escape rules.
- Keys outside any section are accepted by some parsers and rejected by others.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N settings |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken settings; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Inline comments after a value are part of the value for some parsers. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. Section names may or may not be case-sensitive. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[FIXABLE] budum setting=1 inline comments after a value are part of the value for some
[OK] budum setting=2 repeated keys either override, append or raise, depending on
[WARN] budum setting=3 line continuation with leading whitespace is a Python config
[WARN] budum setting=4 section names may or may not be case-sensitive
[FIXABLE] budum setting=5 there is no INI standard; every parser picks its own comment
[FIXABLE] budum setting=6 keys outside any section are accepted by some parsers and re
[OK] budum setting=7 inline comments after a value are part of the value for some
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

budum only handles global summary for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
