# gigaq

gigaq validates file paths for hidden audit and reports problems in a stable, sortable format.

Hidden audit checks for file paths (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

| Point 1 |
|--------|
| Zero dependencies; requires Python 3.10 or newer. |

## Quick start

```sh
python -m gigaq sample.path
```

| Point 2 |
|--------|
| From code: |

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

| Point 3 |
|--------|
| Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read. |

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## The problem

| Point 4 |
|--------|
| What goes wrong in practice: Windows accepts both slashes but some APIs only one; and separately, reserved names like CON and NUL cannot be files on Windows. |

## Checks

- Path length limits differ between systems and APIs.
- Case-insensitive file systems make Readme.md and README.md collide.
- Symlinks can make two different paths point to one file.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

| Point 5 |
|--------|
| Pull requests should add a test that fails before the fix. |

## Reference

| Point 6 |
|--------|
| Windows accepts both slashes but some APIs only one. |
| Reserved names like CON and NUL cannot be files on Windows. |
| Path length limits differ between systems and APIs. |
| Case-insensitive file systems make Readme.md and README.md collide. |
| Symlinks can make two different paths point to one file. |
| Unicode file names may be stored in NFC or NFD depending on the OS. |

## Example run

```
[WARN] gigaq path=1 Windows accepts both slashes but some APIs only one
[OK] gigaq path=2 reserved names like CON and NUL cannot be files on Windows
[OK] gigaq path=3 path length limits differ between systems and APIs
[OK] gigaq path=4 case-insensitive file systems make Readme.md and README.md c
[OK] gigaq path=5 symlinks can make two different paths point to one file
```

## How it is tested

| Point 7 |
|--------|
| Tests run every check against small inputs and compare the result with a golden file. |
| Regressions get a new golden file. |

## Principles

| Point 8 |
|--------|
| Stable ordering of results. |
| Results on stdout, errors on stderr. |
| Everything is a command-line option. |

## Releases

- 0.1.0 published as a GitHub release.

## Scope

| Point 9 |
|--------|
| gigaq only handles hidden audit for file paths. |
| Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable. |

## Status

| Point 10 |
|---------|
| The project is young but used daily. |
| Each release is listed on the releases page with notes, and the changelog file mirrors those notes. |
