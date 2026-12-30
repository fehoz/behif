# qakov

qakov exists because name sort on archives kept going wrong in our scripts.

Name sort checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Edge cases drive this project. Example one: ZIP file names have no fixed encoding unless the UTF-8 flag is set. Example two: a small archive can expand to a huge size (decompression bombs).

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m qakov sample.zip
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
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N entrys |
| `--json` | emit a JSON array of findings |

## Checks

- Entries with ../ in the name can write outside the target directory (zip slip).
- Timestamps in zip have two-second resolution and no time zone.
- Tar stores Unix permissions and owners that zip usually does not.
- The central directory at the end of a zip is the authoritative index.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken entrys; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index.

## Example run

```
[FIXABLE] qakov entry=1 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] qakov entry=2 a small archive can expand to a huge size (decompression bom
[FIXABLE] qakov entry=3 entries with ../ in the name can write outside the target di
[WARN] qakov entry=4 timestamps in zip have two-second resolution and no time zon
[WARN] qakov entry=5 tar stores Unix permissions and owners that zip usually does
[WARN] qakov entry=6 the central directory at the end of a zip is the authoritati
[WARN] qakov entry=7 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
