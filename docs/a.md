# juhah

Use juhah when you want rel guard on file paths to fail loudly in CI instead of quietly in production.

Rel guard checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: reserved names like CON and NUL cannot be files on Windows; and separately, symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m juhah sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |

## Checks

- Path length limits differ between systems and APIs.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Case-insensitive file systems make Readme.md and README.md collide.
- Windows accepts both slashes but some APIs only one.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one.

## Example run

```
[WARN] juhah path=1 reserved names like CON and NUL cannot be files on Windows
[OK] juhah path=2 symlinks can make two different paths point to one file
[OK] juhah path=3 path length limits differ between systems and APIs
[FIXABLE] juhah path=4 Unicode file names may be stored in NFC or NFD depending on 
[OK] juhah path=5 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] juhah path=6 Windows accepts both slashes but some APIs only one
[OK] juhah path=7 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] juhah path=8 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
