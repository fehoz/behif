# depub

depub exists because perm sort on archives kept going wrong in our scripts.

Perm sort checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Timestamps in zip have two-second resolution and no time zone. That alone justifies a check. Add the fact that a small archive can expand to a huge size (decompression bombs).

## Quick start

```sh
python -m depub sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Tar stores Unix permissions and owners that zip usually does not.
- The central directory at the end of a zip is the authoritative index.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

Timestamps in zip have two-second resolution and no time zone. A small archive can expand to a huge size (decompression bombs). Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index. ZIP file names have no fixed encoding unless the UTF-8 flag is set. Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[FIXABLE] depub entry=1 timestamps in zip have two-second resolution and no time zon
[WARN] depub entry=2 a small archive can expand to a huge size (decompression bom
[FIXABLE] depub entry=3 tar stores Unix permissions and owners that zip usually does
[WARN] depub entry=4 the central directory at the end of a zip is the authoritati
[OK] depub entry=5 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] depub entry=6 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

depub only handles perm sort for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
