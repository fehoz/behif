# sinor

sinor exists because mtime watch on archives kept going wrong in our scripts.

Mtime watch checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m sinor sample.zip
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
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N entrys |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: a small archive can expand to a huge size (decompression bombs). Example two: timestamps in zip have two-second resolution and no time zone.

## Checks

- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- The central directory at the end of a zip is the authoritative index.
- Tar stores Unix permissions and owners that zip usually does not.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[FIXABLE] sinor entry=1 a small archive can expand to a huge size (decompression bom
[WARN] sinor entry=2 timestamps in zip have two-second resolution and no time zon
[FIXABLE] sinor entry=3 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] sinor entry=4 the central directory at the end of a zip is the authoritati
[FIXABLE] sinor entry=5 tar stores Unix permissions and owners that zip usually does
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

sinor only handles mtime watch for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
