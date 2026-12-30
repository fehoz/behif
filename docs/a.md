# jafik

jafik is a Python utility that inspects TLS certificates for keysize guard issues and returns a precise exit code.

jafik - keysize guard for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jafik sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, wildcards cover exactly one label, not sub-subdomains.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
jafik [repair] certificate #1: intermediate certificates must be sent by the server; client
jafik [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
jafik [note] certificate #3: clock skew on a client makes a fresh certificate look not-ye
jafik [repair] certificate #4: PEM bundles can hold certificates in any order, but servers 
jafik [note] certificate #5: public certificate lifetimes are capped and keep getting sho
jafik [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
jafik [repair] certificate #7: intermediate certificates must be sent by the server; client
jafik [note] certificate #8: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## vaqef

vaqef checks checksums and digests for b64url lint problems and prints a short, stable report you can diff in CI.

vaqef only handles b64url lint for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## quvur

quvur validates XML documents for xpath report and reports problems in a stable, sortable format.

What goes wrong in practice: namespace prefixes are arbitrary; only the URI identifies the namespace; and separately, attribute order is not significant, so canonical form needs sorting.

- External entities can read local files if the parser resolves them (XXE).
- CDATA sections and escaped text are equivalent after parsing.
- Whitespace between elements may or may not be significant.
- An XML declaration's encoding must match the actual bytes.

Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting. External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant. An XML declaration's encoding must match the actual bytes.

## jasec

jasec is a Python utility that inspects geographic coordinates for bbox summary issues and returns a precise exit code.

jasec only handles bbox summary for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## cugug

Use cugug when you want meta score on image metadata to fail loudly in CI instead of quietly in production.

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. That alone justifies a check. Add the fact that resizing tools often drop metadata silently.

- EXIF date-times have no time zone unless the offset tags are present.
- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.
- EXIF orientation means stored pixels may be rotated relative to display.

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display.

## taveq

taveq: point it at your geographic coordinates, get a list of ring sort findings, nothing more.

taveq only handles ring sort for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
