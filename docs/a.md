# tabuw

tabuw exists because sep summary on file paths kept going wrong in our scripts.

Sep summary checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m tabuw sample.path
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
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--apply` | write fixes to a new file |

## The problem

Path length limits differ between systems and APIs. That alone justifies a check. Add the fact that Unicode file names may be stored in NFC or NFD depending on the OS.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file.

## Example run

```
[FIXABLE] tabuw path=1 path length limits differ between systems and APIs
[FIXABLE] tabuw path=2 Unicode file names may be stored in NFC or NFD depending on 
[WARN] tabuw path=3 case-insensitive file systems make Readme.md and README.md c
[OK] tabuw path=4 Windows accepts both slashes but some APIs only one
[OK] tabuw path=5 reserved names like CON and NUL cannot be files on Windows
[OK] tabuw path=6 symlinks can make two different paths point to one file
[OK] tabuw path=7 path length limits differ between systems and APIs
[WARN] tabuw path=8 Unicode file names may be stored in NFC or NFD depending on 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tabuw only handles sep summary for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
