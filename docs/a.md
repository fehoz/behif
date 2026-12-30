# vezid

vezid exists because software fix on image metadata kept going wrong in our scripts. It runs 1,592 checks.

Software fix checks for image metadata (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

EXIF date-times have no time zone unless the offset tags are present. That alone justifies a check. Add the fact that EXIF orientation means stored pixels may be rotated relative to display.

## Quick start

```sh
python -m vezid sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Metadata can leak location and device details when images are shared.
- XMP and IPTC can hold conflicting values for the same field.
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
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Example run

```
[OK] vezid tag=1 EXIF date-times have no time zone unless the offset tags are
[OK] vezid tag=2 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] vezid tag=3 metadata can leak location and device details when images ar
[WARN] vezid tag=4 XMP and IPTC can hold conflicting values for the same field
[WARN] vezid tag=5 resizing tools often drop metadata silently
[FIXABLE] vezid tag=6 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] vezid tag=7 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] vezid tag=8 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vezid only handles software fix for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
