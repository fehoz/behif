# seqed

Use seqed when you want global trace on INI and config files to fail loudly in CI instead of quietly in production.

Global trace checks for INI and config files (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

| Point 1 |
|--------|
| What goes wrong in practice: keys outside any section are accepted by some parsers and rejected by others; and separately, repeated keys either override, append or raise, depending on the library. |

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

| Point 2 |
|--------|
| Zero dependencies; requires Python 3.10 or newer. |

## Quick start

```sh
python -m seqed sample.ini
```

| Point 3 |
|--------|
| From code: |

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

| Point 4 |
|--------|
| Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read. |

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- There is no INI standard; every parser picks its own comment and escape rules.
- Section names may or may not be case-sensitive.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

## Not supported

| Point 5 |
|--------|
| No automatic repair of broken settings; they are listed instead. |

## Reporting issues

| Point 6 |
|--------|
| Please paste the exact input; most bugs are edge cases. |

## Reference

| Point 7 |
|--------|
| Keys outside any section are accepted by some parsers and rejected by others. |
| Repeated keys either override, append or raise, depending on the library. |
| Line continuation with leading whitespace is a Python configparser feature. |
| There is no INI standard; every parser picks its own comment and escape rules. |
| Section names may or may not be case-sensitive. |
| Inline comments after a value are part of the value for some parsers. |

## Example run

```
[OK] seqed setting=1 keys outside any section are accepted by some parsers and re
[WARN] seqed setting=2 repeated keys either override, append or raise, depending on
[WARN] seqed setting=3 line continuation with leading whitespace is a Python config
[WARN] seqed setting=4 there is no INI standard; every parser picks its own comment
[FIXABLE] seqed setting=5 section names may or may not be case-sensitive
[WARN] seqed setting=6 inline comments after a value are part of the value for some
```

## How it is tested

| Point 8 |
|--------|
| Tests run every check against small inputs and compare the result with a golden file. |
| Regressions get a new golden file. |

## Principles

| Point 9 |
|--------|
| Unclear input is flagged rather than interpreted. |
| Stable ordering of results. |
| Everything is a command-line option. |

## Releases

- 0.1.0 published as a GitHub release.
