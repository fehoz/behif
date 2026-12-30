# meqap

meqap validates image metadata for thumb lint and reports problems in a stable, sortable format.

Thumb lint checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Edge cases drive this project. Example one: GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Example two: EXIF date-times have no time zone unless the offset tags are present.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m meqap sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Checks

- Resizing tools often drop metadata silently.
- Metadata can leak location and device details when images are shared.
- EXIF orientation means stored pixels may be rotated relative to display.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[OK] meqap tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] meqap tag=2 EXIF date-times have no time zone unless the offset tags are
[OK] meqap tag=3 resizing tools often drop metadata silently
[FIXABLE] meqap tag=4 metadata can leak location and device details when images ar
[OK] meqap tag=5 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] meqap tag=6 XMP and IPTC can hold conflicting values for the same field
[WARN] meqap tag=7 GPS coordinates in EXIF are rationals in degrees, minutes an
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
