# panap

Use panap when you want mtime score on archives to fail loudly in CI instead of quietly in production.

Mtime score checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m panap sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N entrys |
| `--no-output` | only the exit status matters |

## The problem

Edge cases drive this project. Example one: tar stores Unix permissions and owners that zip usually does not. Example two: entries with ../ in the name can write outside the target directory (zip slip).

## Checks

- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- The central directory at the end of a zip is the authoritative index.
- A small archive can expand to a huge size (decompression bombs).

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Tar stores Unix permissions and owners that zip usually does not. Entries with ../ in the name can write outside the target directory (zip slip). ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone.

## Example run

```
[WARN] panap entry=1 tar stores Unix permissions and owners that zip usually does
[WARN] panap entry=2 entries with ../ in the name can write outside the target di
[FIXABLE] panap entry=3 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] panap entry=4 the central directory at the end of a zip is the authoritati
[FIXABLE] panap entry=5 a small archive can expand to a huge size (decompression bom
[FIXABLE] panap entry=6 timestamps in zip have two-second resolution and no time zon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
