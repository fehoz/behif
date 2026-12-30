# sebok

sebok exists because unc score on file paths kept going wrong in our scripts.

Unc score checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m sebok sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: Unicode file names may be stored in NFC or NFD depending on the OS. Example two: path length limits differ between systems and APIs.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.
- Case-insensitive file systems make Readme.md and README.md collide.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads paths incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file.

## Example run

```
[FIXABLE] sebok path=1 Unicode file names may be stored in NFC or NFD depending on 
[OK] sebok path=2 path length limits differ between systems and APIs
[OK] sebok path=3 Windows accepts both slashes but some APIs only one
[WARN] sebok path=4 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

sebok only handles unc score for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
