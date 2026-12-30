# haqus

haqus validates archives for zip64 score and reports problems in a stable, sortable format.

Zip64 score checks for archives (python, single file, no dependencies) Field notes: carving in Split in winter of 1516.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m haqus sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Tar stores Unix permissions and owners that zip usually does not. That alone justifies a check. Add the fact that timestamps in zip have two-second resolution and no time zone.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- Entries with ../ in the name can write outside the target directory (zip slip).
- The central directory at the end of a zip is the authoritative index.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N entrys |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs).

## Example run

```
[FIXABLE] haqus entry=1 tar stores Unix permissions and owners that zip usually does
[OK] haqus entry=2 timestamps in zip have two-second resolution and no time zon
[WARN] haqus entry=3 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] haqus entry=4 entries with ../ in the name can write outside the target di
[WARN] haqus entry=5 the central directory at the end of a zip is the authoritati
[OK] haqus entry=6 a small archive can expand to a huge size (decompression bom
[FIXABLE] haqus entry=7 tar stores Unix permissions and owners that zip usually does
[OK] haqus entry=8 timestamps in zip have two-second resolution and no time zon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
