# hadek

hadek validates image metadata for exposure fix and reports problems in a stable, sortable format.

Exposure fix checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: EXIF orientation means stored pixels may be rotated relative to display; and separately, EXIF date-times have no time zone unless the offset tags are present.

## Quick start

```sh
python -m hadek sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- Resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently.

## Example run

```
[FIXABLE] hadek tag=1 EXIF orientation means stored pixels may be rotated relative
[WARN] hadek tag=2 EXIF date-times have no time zone unless the offset tags are
[WARN] hadek tag=3 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] hadek tag=4 metadata can leak location and device details when images ar
[OK] hadek tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] hadek tag=6 resizing tools often drop metadata silently
[OK] hadek tag=7 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] hadek tag=8 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hadek only handles exposure fix for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
