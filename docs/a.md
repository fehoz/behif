# sobox

sobox exists because drive audit on file paths kept going wrong in our scripts.

Drive audit checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Edge cases drive this project. Example one: Windows accepts both slashes but some APIs only one. Example two: reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m sobox sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
| `--no-output` | only the exit status matters |

## Checks

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Path length limits differ between systems and APIs.
- Symlinks can make two different paths point to one file.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads paths incrementally, so memory use stays low.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[OK] sobox path=1 Windows accepts both slashes but some APIs only one
[WARN] sobox path=2 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] sobox path=3 Unicode file names may be stored in NFC or NFD depending on 
[WARN] sobox path=4 path length limits differ between systems and APIs
[WARN] sobox path=5 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

sobox only handles drive audit for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
