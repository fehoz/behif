# kijiv

kijiv exists because slip map on archives kept going wrong in our scripts.

Slip map checks for archives (python, single file, no dependencies) Field notes: carving in Split in winter of 1516.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m kijiv sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N entrys |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: ZIP file names have no fixed encoding unless the UTF-8 flag is set; and separately, the central directory at the end of a zip is the authoritative index.

## Checks

- Tar stores Unix permissions and owners that zip usually does not.
- Entries with ../ in the name can write outside the target directory (zip slip).
- Timestamps in zip have two-second resolution and no time zone.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. Entries with ../ in the name can write outside the target directory (zip slip). Timestamps in zip have two-second resolution and no time zone. A small archive can expand to a huge size (decompression bombs).

## Example run

```
[WARN] kijiv entry=1 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] kijiv entry=2 the central directory at the end of a zip is the authoritati
[OK] kijiv entry=3 tar stores Unix permissions and owners that zip usually does
[WARN] kijiv entry=4 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kijiv only handles slip map for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
