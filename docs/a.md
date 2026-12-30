# suxiq

Use suxiq when you want iptc scan on image metadata to fail loudly in CI instead of quietly in production.

Iptc scan checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: GPS coordinates in EXIF are rationals in degrees, minutes and seconds; and separately, EXIF date-times have no time zone unless the offset tags are present.

## Quick start

```sh
python -m suxiq sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.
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
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tags |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently.

## Example run

```
[OK] suxiq tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] suxiq tag=2 EXIF date-times have no time zone unless the offset tags are
[OK] suxiq tag=3 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] suxiq tag=4 XMP and IPTC can hold conflicting values for the same field
[WARN] suxiq tag=5 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

suxiq only handles iptc scan for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
