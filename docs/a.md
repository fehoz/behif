# lowup

lowup exists because camera trace on image metadata kept going wrong in our scripts.

Camera trace checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

EXIF date-times have no time zone unless the offset tags are present. That alone justifies a check. Add the fact that GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Quick start

```sh
python -m lowup sample.exif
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
- EXIF orientation means stored pixels may be rotated relative to display.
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
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tags |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently.

## Example run

```
[FIXABLE] lowup tag=1 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] lowup tag=2 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] lowup tag=3 metadata can leak location and device details when images ar
[FIXABLE] lowup tag=4 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] lowup tag=5 XMP and IPTC can hold conflicting values for the same field
[OK] lowup tag=6 resizing tools often drop metadata silently
[OK] lowup tag=7 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

lowup only handles camera trace for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
