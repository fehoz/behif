# comun

Use comun when you want software sort on image metadata to fail loudly in CI instead of quietly in production.

Software sort checks for image metadata (python, single file, no dependencies) Field notes: carving in Split in winter of 1516.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m comun sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: GPS coordinates in EXIF are rationals in degrees, minutes and seconds; and separately, XMP and IPTC can hold conflicting values for the same field.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- EXIF date-times have no time zone unless the offset tags are present.
- EXIF orientation means stored pixels may be rotated relative to display.
- Metadata can leak location and device details when images are shared.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently.

## Example run

```
[FIXABLE] comun tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] comun tag=2 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] comun tag=3 EXIF date-times have no time zone unless the offset tags are
[OK] comun tag=4 EXIF orientation means stored pixels may be rotated relative
[WARN] comun tag=5 metadata can leak location and device details when images ar
[OK] comun tag=6 resizing tools often drop metadata silently
[FIXABLE] comun tag=7 GPS coordinates in EXIF are rationals in degrees, minutes an
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
