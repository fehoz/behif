# lekep

lekep validates INI and config files for repeat stats and reports problems in a stable, sortable format.

Repeat stats checks for INI and config files (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: there is no INI standard; every parser picks its own comment and escape rules; and separately, line continuation with leading whitespace is a Python configparser feature.

## Quick start

```sh
python -m lekep sample.ini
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
- Keys outside any section are accepted by some parsers and rejected by others.
- Repeated keys either override, append or raise, depending on the library.
- Section names may or may not be case-sensitive.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken settings; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. Section names may or may not be case-sensitive.

## Example run

```
[FIXABLE] lekep setting=1 there is no INI standard; every parser picks its own comment
[WARN] lekep setting=2 line continuation with leading whitespace is a Python config
[FIXABLE] lekep setting=3 inline comments after a value are part of the value for some
[OK] lekep setting=4 keys outside any section are accepted by some parsers and re
[FIXABLE] lekep setting=5 repeated keys either override, append or raise, depending on
[FIXABLE] lekep setting=6 section names may or may not be case-sensitive
[WARN] lekep setting=7 there is no INI standard; every parser picks its own comment
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

lekep only handles repeat stats for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
