# kuwer

kuwer exists because flash map on image metadata kept going wrong in our scripts. Bench niludet, mirror dusibug.

Flash map checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m kuwer sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

EXIF date-times have no time zone unless the offset tags are present. That alone justifies a check. Add the fact that EXIF orientation means stored pixels may be rotated relative to display.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- Resizing tools often drop metadata silently.
- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a [JSON](https://www.json.org/json-en.html) array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared.

## Example run

```
[WARN] kuwer tag=1 EXIF date-times have no time zone unless the offset tags are
[WARN] kuwer tag=2 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] kuwer tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] kuwer tag=4 resizing tools often drop metadata silently
[WARN] kuwer tag=5 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
