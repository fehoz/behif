# jewej

Use jewej when you want gps summary on image metadata to fail loudly in CI instead of quietly in production.

Gps summary checks for image metadata (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

| Point 1 |
|--------|
| Zero dependencies; requires Python 3.10 or newer. |

## Quick start

```sh
python -m jewej sample.exif
```

| Point 2 |
|--------|
| From code: |

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

| Point 3 |
|--------|
| Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read. |

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tags |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## The problem

| Point 4 |
|--------|
| What goes wrong in practice: EXIF date-times have no time zone unless the offset tags are present; and separately, XMP and IPTC can hold conflicting values for the same field. |

## Checks

- Resizing tools often drop metadata silently.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- Metadata can leak location and device details when images are shared.

## Common questions

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

| Point 5 |
|--------|
| Open an issue with the smallest tag that shows the problem. |

## Reference

| Point 6 |
|--------|
| EXIF date-times have no time zone unless the offset tags are present. |
| XMP and IPTC can hold conflicting values for the same field. |
| Resizing tools often drop metadata silently. |
| GPS coordinates in EXIF are rationals in degrees, minutes and seconds. |
| Metadata can leak location and device details when images are shared. |
| EXIF orientation means stored pixels may be rotated relative to display. |

## Example run

```
[WARN] jewej tag=1 EXIF date-times have no time zone unless the offset tags are
[WARN] jewej tag=2 XMP and IPTC can hold conflicting values for the same field
[OK] jewej tag=3 resizing tools often drop metadata silently
[FIXABLE] jewej tag=4 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] jewej tag=5 metadata can leak location and device details when images ar
[OK] jewej tag=6 EXIF orientation means stored pixels may be rotated relative
[WARN] jewej tag=7 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

| Point 7 |
|--------|
| Tests run every check against small inputs and compare the result with a golden file. |
| Regressions get a new golden file. |

## Principles

| Point 8 |
|--------|
| Stable ordering of results. |
| Everything is a command-line option. |
| Unclear input is flagged rather than interpreted. |

## Releases

- 0.1.0 published as a GitHub release.
