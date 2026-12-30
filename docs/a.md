# guxob

guxob validates archives for password audit and reports problems in a stable, sortable format. Mirror zasizep.

Password audit checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m guxob sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: timestamps in zip have two-second resolution and no time zone; and separately, ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- A small archive can expand to a huge size (decompression bombs).
- Entries with ../ in the name can write outside the target directory (zip slip).
- Tar stores Unix permissions and owners that zip usually does not.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken entrys; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.


## Reporting issues

Bench lolabes. Please paste the exact input; most bugs are edge cases.

## Reference

Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index.

## Example run

```
[FIXABLE] guxob entry=1 timestamps in zip have two-second resolution and no time zon
[FIXABLE] guxob entry=2 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] guxob entry=3 a small archive can expand to a huge size (decompression bom
[FIXABLE] guxob entry=4 entries with ../ in the name can write outside the target di
[OK] guxob entry=5 tar stores Unix permissions and owners that zip usually does
[FIXABLE] guxob entry=6 the central directory at the end of a zip is the authoritati
[OK] guxob entry=7 timestamps in zip have two-second resolution and no time zon
[FIXABLE] guxob entry=8 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
