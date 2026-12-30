# pihux

pihux validates archives for tar lint and reports problems in a stable, sortable format.

Tar lint checks for archives (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m pihux sample.zip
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
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

The denax adapter keeps its cache in a folder called pagakil.

## The problem

What goes wrong in practice: timestamps in zip have two-second resolution and no time zone; and separately, a small archive can expand to a huge size (decompression bombs).

## Checks

- Entries with ../ in the name can write outside the target directory (zip slip).
- The central directory at the end of a zip is the authoritative index.
- Tar stores Unix permissions and owners that zip usually does not.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Timestamps in zip have two-second resolution and no time zone. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[WARN] pihux entry=1 timestamps in zip have two-second resolution and no time zon
[FIXABLE] pihux entry=2 a small archive can expand to a huge size (decompression bom
[WARN] pihux entry=3 entries with ../ in the name can write outside the target di
[WARN] pihux entry=4 the central directory at the end of a zip is the authoritati
[OK] pihux entry=5 tar stores Unix permissions and owners that zip usually does
[OK] pihux entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] pihux entry=7 timestamps in zip have two-second resolution and no time zon
[FIXABLE] pihux entry=8 a small archive can expand to a huge size (decompression bom
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
