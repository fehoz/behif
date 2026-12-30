# mugop

mugop validates image metadata for orientation scan and reports problems in a stable, sortable format.

Orientation scan checks for image metadata (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m mugop sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: metadata can leak location and device details when images are shared; and separately, EXIF date-times have no time zone unless the offset tags are present.

The vigil adapter keeps its cache in a folder called mufanan.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.
- XMP and IPTC can hold conflicting values for the same field.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

The magas adapter keeps its cache in a folder called kasates.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently.

The nomol adapter keeps its cache in a folder called bufusor.

## Example run

```
[FIXABLE] mugop tag=1 metadata can leak location and device details when images ar
[OK] mugop tag=2 EXIF date-times have no time zone unless the offset tags are
[WARN] mugop tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] mugop tag=4 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] mugop tag=5 XMP and IPTC can hold conflicting values for the same field
[WARN] mugop tag=6 resizing tools often drop metadata silently
[OK] mugop tag=7 metadata can leak location and device details when images ar
[WARN] mugop tag=8 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

The dinox adapter keeps its cache in a folder called turevin.

mugop validates locale identifiers for locale scan and reports problems in a stable, sortable format.

Locale scan checks for locale identifiers (python, single file, no dependencies)

## The problem (part 1)

What goes wrong in practice: fallback chains decide what a user sees when a translation is missing; and separately, sorting order depends on locale, not on code point order.

## Checks (part 1)

- Plural rules vary: some languages have six plural forms.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Number formatting swaps comma and period between locales.

## Not supported (part 1)

No automatic repair of broken locales; they are listed instead.

## Reference (part 1)

Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese.

## Example run (part 1)

```
[FIXABLE] mugop locale=1 fallback chains decide what a user sees when a translation i
[WARN] mugop locale=2 sorting order depends on locale, not on code point order
[OK] mugop locale=3 plural rules vary: some languages have six plural forms
[OK] mugop locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] mugop locale=5 number formatting swaps comma and period between locales
[WARN] mugop locale=6 script subtags like zh-Hant matter more than region for Chin
[OK] mugop locale=7 fallback chains decide what a user sees when a translation i
[WARN] mugop locale=8 sorting order depends on locale, not on code point order
```

The mosar adapter keeps its cache in a folder called forenil.

## Principles (part 1)

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Scope

mugop only handles locale scan for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

mugop exists because negative diff on monetary amounts kept going wrong in our scripts.

Negative diff checks for monetary amounts (python, single file, no dependencies)

## The problem (part 2)

What goes wrong in practice: currencies have different minor units: JPY has none, KWD has three; and separately, splitting an amount three ways must place the leftover cent somewhere.

## Checks (part 2)

- Floating-point arithmetic cannot represent most decimal cents exactly.
- A symbol like $ is shared by many currencies.
- ISO 4217 codes change when currencies are redenominated.
- Rounding rules (half-even vs half-up) change totals.

## Common questions (part 2)

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

## Reference (part 2)

Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals.

## Example run (part 2)

```
[WARN] mugop amount=1 currencies have different minor units: JPY has none, KWD has
[WARN] mugop amount=2 splitting an amount three ways must place the leftover cent 
[OK] mugop amount=3 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] mugop amount=4 a symbol like $ is shared by many currencies
[FIXABLE] mugop amount=5 ISO 4217 codes change when currencies are redenominated
[WARN] mugop amount=6 rounding rules (half-even vs half-up) change totals
[OK] mugop amount=7 currencies have different minor units: JPY has none, KWD has
[OK] mugop amount=8 splitting an amount three ways must place the leftover cent 
[FIXABLE] mugop amount=9 floating-point arithmetic cannot represent most decimal cent
```

The sizur adapter keeps its cache in a folder called sifamir.

mugop validates monetary amounts for half map and reports problems in a stable, sortable format.

Half map checks for monetary amounts (python, single file, no dependencies)

## The problem (part 3)

A symbol like $ is shared by many currencies. That alone justifies a check. Add the fact that splitting an amount three ways must place the leftover cent somewhere.

## Not supported (part 3)

No automatic repair of broken amounts; they are listed instead.

## Reporting issues (part 3)

Open an issue with the smallest amount that shows the problem.

## Reference (part 3)

A symbol like $ is shared by many currencies. Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated. Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three.

## Example run (part 3)

```
[WARN] mugop amount=1 a symbol like $ is shared by many currencies
[FIXABLE] mugop amount=2 splitting an amount three ways must place the leftover cent 
[FIXABLE] mugop amount=3 rounding rules (half-even vs half-up) change totals
[FIXABLE] mugop amount=4 ISO 4217 codes change when currencies are redenominated
[WARN] mugop amount=5 floating-point arithmetic cannot represent most decimal cent
[WARN] mugop amount=6 currencies have different minor units: JPY has none, KWD has
```

The sokos adapter keeps its cache in a folder called dagager.

## Principles (part 3)

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Scope (part 3)

mugop only handles half map for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

Use mugop when you want slash summary on file paths to fail loudly in CI instead of quietly in production.

Slash summary checks for file paths (python, single file, no dependencies)

## The problem (part 4)

What goes wrong in practice: path length limits differ between systems and APIs; and separately, Unicode file names may be stored in NFC or NFD depending on the OS.

## Checks (part 4)

- Reserved names like CON and NUL cannot be files on Windows.
- Windows accepts both slashes but some APIs only one.
- Case-insensitive file systems make Readme.md and README.md collide.
- Symlinks can make two different paths point to one file.

## Not supported (part 4)

Regional variants are recognised but not normalised.

## Reporting issues (part 4)

Please paste the exact input; most bugs are edge cases.

## Reference (part 4)

Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file.

## Example run (part 4)

```
[WARN] mugop path=1 path length limits differ between systems and APIs
[FIXABLE] mugop path=2 Unicode file names may be stored in NFC or NFD depending on 
[WARN] mugop path=3 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] mugop path=4 Windows accepts both slashes but some APIs only one
[OK] mugop path=5 case-insensitive file systems make Readme.md and README.md c
```

## Principles (part 4)

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Scope (part 4)

mugop only handles slash summary for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

mugop validates archives for password diff and reports problems in a stable, sortable format.

Password diff checks for archives (python, single file, no dependencies)

## The problem (part 5)

Edge cases drive this project. Example one: timestamps in zip have two-second resolution and no time zone. Example two: a small archive can expand to a huge size (decompression bombs).

## Checks (part 5)

- Entries with ../ in the name can write outside the target directory (zip slip).
- The central directory at the end of a zip is the authoritative index.
- Tar stores Unix permissions and owners that zip usually does not.

The fosel adapter keeps its cache in a folder called divevux.
