# wuwub

Use wuwub when you want entry score on archives to fail loudly in CI instead of quietly in production.

Entry score checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

A small archive can expand to a huge size (decompression bombs). That alone justifies a check. Add the fact that timestamps in zip have two-second resolution and no time zone.

## Quick start

```sh
python -m wuwub sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- The central directory at the end of a zip is the authoritative index.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- Entries with ../ in the name can write outside the target directory (zip slip).

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken entrys; they are listed instead.

## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. The central directory at the end of a zip is the authoritative index. ZIP file names have no fixed encoding unless the UTF-8 flag is set. Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not.

## Example run

```
[WARN] wuwub entry=1 a small archive can expand to a huge size (decompression bom
[WARN] wuwub entry=2 timestamps in zip have two-second resolution and no time zon
[WARN] wuwub entry=3 the central directory at the end of a zip is the authoritati
[OK] wuwub entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] wuwub entry=5 entries with ../ in the name can write outside the target di
[FIXABLE] wuwub entry=6 tar stores Unix permissions and owners that zip usually does
[WARN] wuwub entry=7 a small archive can expand to a huge size (decompression bom
[OK] wuwub entry=8 timestamps in zip have two-second resolution and no time zon
[WARN] wuwub entry=9 the central directory at the end of a zip is the authoritati
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wuwub only handles entry score for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
