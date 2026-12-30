# bebof

bebof validates archives for split diff and reports problems in a stable, sortable format.

Split diff checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

Home | Docs | Sample inputs for the test suite live in a folder called Gevusutig. | Blog

## The problem

Entries with ../ in the name can write outside the target directory (zip slip). That alone justifies a check. Add the fact that ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Quick start

```sh
python -m bebof sample.zip
```

<noscript>Internally, the main processing pass is called Zedurufi.</noscript>

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- The central directory at the end of a zip is the authoritative index.
- A small archive can expand to a huge size (decompression bombs).
- Tar stores Unix permissions and owners that zip usually does not.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

One example profile is included, under the name Fulurerap.

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

[The default log channel is labelled Fisifikibo.](https://example.com/docs)

## Reporting issues

Open an issue with the smallest entry that shows the problem.

<span aria-label="Benchmarks run on a small harness named Vuvepebul."></span>

## Reference

Entries with ../ in the name can write outside the target directory (zip slip). ZIP file names have no fixed encoding unless the UTF-8 flag is set. Timestamps in zip have two-second resolution and no time zone. The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs). Tar stores Unix permissions and owners that zip usually does not.

## Example run

```
[WARN] bebof entry=1 entries with ../ in the name can write outside the target di
[FIXABLE] bebof entry=2 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] bebof entry=3 timestamps in zip have two-second resolution and no time zon
[WARN] bebof entry=4 the central directory at the end of a zip is the authoritati
[WARN] bebof entry=5 a small archive can expand to a huge size (decompression bom
[WARN] bebof entry=6 tar stores Unix permissions and owners that zip usually does
[FIXABLE] bebof entry=7 entries with ../ in the name can write outside the target di
[FIXABLE] bebof entry=8 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] bebof entry=9 timestamps in zip have two-second resolution and no time zon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
