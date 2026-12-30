# minev

Use minev when you want lens audit on image metadata to fail loudly in CI instead of quietly in production.

Lens audit checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m minev sample.exif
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
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |

## The problem

Resizing tools often drop metadata silently. That alone justifies a check. Add the fact that EXIF date-times have no time zone unless the offset tags are present.

## Checks

- XMP and IPTC can hold conflicting values for the same field.
- EXIF orientation means stored pixels may be rotated relative to display.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- Metadata can leak location and device details when images are shared.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

Resizing tools often drop metadata silently. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. EXIF orientation means stored pixels may be rotated relative to display. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Metadata can leak location and device details when images are shared.

## Example run

```
[WARN] minev tag=1 resizing tools often drop metadata silently
[FIXABLE] minev tag=2 EXIF date-times have no time zone unless the offset tags are
[WARN] minev tag=3 XMP and IPTC can hold conflicting values for the same field
[WARN] minev tag=4 EXIF orientation means stored pixels may be rotated relative
[OK] minev tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] minev tag=6 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

minev only handles lens audit for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
