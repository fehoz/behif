# jukap

jukap exists because orient lint on image metadata kept going wrong in our scripts.

Orient lint checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: metadata can leak location and device details when images are shared; and separately, EXIF date-times have no time zone unless the offset tags are present.

## Quick start

```sh
python -m jukap sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- Resizing tools often drop metadata silently.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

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
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[FIXABLE] jukap tag=1 metadata can leak location and device details when images ar
[FIXABLE] jukap tag=2 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] jukap tag=3 EXIF orientation means stored pixels may be rotated relative
[WARN] jukap tag=4 resizing tools often drop metadata silently
[OK] jukap tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] jukap tag=6 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] jukap tag=7 metadata can leak location and device details when images ar
[FIXABLE] jukap tag=8 EXIF date-times have no time zone unless the offset tags are
[WARN] jukap tag=9 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jukap only handles orient lint for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
