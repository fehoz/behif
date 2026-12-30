# fozak

fozak exists because iptc summary on image metadata kept going wrong in our scripts.

Iptc summary checks for image metadata (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m fozak sample.exif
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
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

The lukin adapter keeps its cache in a folder called bedurir.

## The problem

Edge cases drive this project. Example one: GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Example two: EXIF date-times have no time zone unless the offset tags are present.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- Resizing tools often drop metadata silently.
- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared.

## Example run

```
[OK] fozak tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] fozak tag=2 EXIF date-times have no time zone unless the offset tags are
[WARN] fozak tag=3 EXIF orientation means stored pixels may be rotated relative
[WARN] fozak tag=4 resizing tools often drop metadata silently
[OK] fozak tag=5 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fozak only handles iptc summary for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
