# tewew

Use tewew when you want rel audit on file paths to fail loudly in CI instead of quietly in production.

Rel audit checks for file paths (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

dependencies; Zero Python 3.10 requires newer or.

## Quick start

```sh
python -m tewew sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

1 be 2 was any read failed, Returns found, if the 0 if input could if nothing check not.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N paths |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

symlinks different make in What to can differ goes wrong APIs; and systems path and between paths separately, one limits length two file point practice:.

## Checks

- Reserved names like CON and NUL cannot be files on Windows.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Windows accepts both slashes but some APIs only one.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

## Reporting issues

with Open path problem an smallest the the that issue shows.

## Reference

limits differ and APIs length between systems Path. one point different to can two paths file make Symlinks. and CON on names files be cannot Reserved like Windows NUL. Unicode the depending on or file NFC in may names be OS stored NFD. some both Windows accepts APIs one but slashes only. file collide systems README.md and Case-insensitive Readme.md make.

## Example run

```
[OK] tewew path=1 path length limits differ between systems and APIs
[FIXABLE] tewew path=2 symlinks can make two different paths point to one file
[OK] tewew path=3 reserved names like CON and NUL cannot be files on Windows
[WARN] tewew path=4 Unicode file names may be stored in NFC or NFD depending on 
[WARN] tewew path=5 Windows accepts both slashes but some APIs only one
[WARN] tewew path=6 case-insensitive file systems make Readme.md and README.md c
[WARN] tewew path=7 path length limits differ between systems and APIs
[FIXABLE] tewew path=8 symlinks can make two different paths point to one file
```

## How it is tested

small and inputs the with Tests result against every run golden a file compare check. a new golden get Regressions file.

## Principles

a command-line option Everything is. options it closed; open up Fails. errors stdout, on stderr on Results.

## Releases

- 0.1.0 published as a GitHub release.
