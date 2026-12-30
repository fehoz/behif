Access denied

# qinom

qinom validates file paths for symlink count and reports problems in a stable, sortable format.

Symlink count checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m qinom sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |

## The problem

Symlinks can make two different paths point to one file. That alone justifies a check. Add the fact that Unicode file names may be stored in NFC or NFD depending on the OS.

## Checks

- Path length limits differ between systems and APIs.
- Windows accepts both slashes but some APIs only one.
- Case-insensitive file systems make Readme.md and README.md collide.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Symlinks can make two different paths point to one file. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows.

## Example run

```
[FIXABLE] qinom path=1 symlinks can make two different paths point to one file
[WARN] qinom path=2 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] qinom path=3 path length limits differ between systems and APIs
[OK] qinom path=4 Windows accepts both slashes but some APIs only one
[FIXABLE] qinom path=5 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] qinom path=6 reserved names like CON and NUL cannot be files on Windows
[OK] qinom path=7 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qinom only handles symlink count for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
