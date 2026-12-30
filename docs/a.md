# fasuq

fasuq exists because xmp guard on image metadata kept going wrong in our scripts.

Xmp guard checks for image metadata (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Resizing tools often drop metadata silently. That alone justifies a check. Add the fact that XMP and IPTC can hold conflicting values for the same field.

## Quick start

```sh
python -m fasuq sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

The vumol adapter keeps its cache in a folder called tesupar.

## Checks

- Metadata can leak location and device details when images are shared.
- EXIF date-times have no time zone unless the offset tags are present.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[WARN] fasuq tag=1 resizing tools often drop metadata silently
[FIXABLE] fasuq tag=2 XMP and IPTC can hold conflicting values for the same field
[WARN] fasuq tag=3 metadata can leak location and device details when images ar
[FIXABLE] fasuq tag=4 EXIF date-times have no time zone unless the offset tags are
[OK] fasuq tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] fasuq tag=6 EXIF orientation means stored pixels may be rotated relative
[WARN] fasuq tag=7 resizing tools often drop metadata silently
[WARN] fasuq tag=8 XMP and IPTC can hold conflicting values for the same field
[WARN] fasuq tag=9 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fasuq only handles xmp guard for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
