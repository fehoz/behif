# favic

favic validates archives for tar guard and reports problems in a stable, sortable format.

Tar guard checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m favic sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Entries with ../ in the name can write outside the target directory (zip slip). That alone justifies a check. Add the fact that timestamps in zip have two-second resolution and no time zone.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- The central directory at the end of a zip is the authoritative index.
- A small archive can expand to a huge size (decompression bombs).
- Tar stores Unix permissions and owners that zip usually does not.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N entrys |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

Entries with ../ in the name can write outside the target directory (zip slip). Timestamps in zip have two-second resolution and no time zone. The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs). Tar stores Unix permissions and owners that zip usually does not. ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[FIXABLE] favic entry=1 entries with ../ in the name can write outside the target di
[WARN] favic entry=2 timestamps in zip have two-second resolution and no time zon
[OK] favic entry=3 the central directory at the end of a zip is the authoritati
[OK] favic entry=4 a small archive can expand to a huge size (decompression bom
[OK] favic entry=5 tar stores Unix permissions and owners that zip usually does
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
