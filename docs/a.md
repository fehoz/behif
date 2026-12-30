# pidaj

pidaj exists because rational watch on image metadata kept going wrong in our scripts.

Rational watch checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m pidaj sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tags |
| `--no-output` | only the exit status matters |

## The problem

EXIF date-times have no time zone unless the offset tags are present. That alone justifies a check. Add the fact that GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Checks

- Metadata can leak location and device details when images are shared.
- XMP and IPTC can hold conflicting values for the same field.
- EXIF orientation means stored pixels may be rotated relative to display.
- Resizing tools often drop metadata silently.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Metadata can leak location and device details when images are shared. XMP and IPTC can hold conflicting values for the same field. EXIF orientation means stored pixels may be rotated relative to display. Resizing tools often drop metadata silently.

## Example run

```
[FIXABLE] pidaj tag=1 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] pidaj tag=2 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] pidaj tag=3 metadata can leak location and device details when images ar
[FIXABLE] pidaj tag=4 XMP and IPTC can hold conflicting values for the same field
[WARN] pidaj tag=5 EXIF orientation means stored pixels may be rotated relative
[WARN] pidaj tag=6 resizing tools often drop metadata silently
[OK] pidaj tag=7 EXIF date-times have no time zone unless the offset tags are
[OK] pidaj tag=8 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] pidaj tag=9 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
