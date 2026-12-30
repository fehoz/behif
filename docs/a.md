# cujed

cujed is a Python utility that inspects URLs for fragment fix issues and returns a precise exit code.

cujed - fragment fix for URLs, in Python


The reference fixture that ships with the project is named Dikikasazi.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Running it

```sh
python -m cujed sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: default ports (80, 443) are usually dropped in canonical form, while a path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed URLs are flagged, not repaired.

The default log channel is labelled Tugetidurop.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
cujed [note] URL #1: default ports (80, 443) are usually dropped in canonical for
cujed [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
cujed [pass] URL #3: query parameter order is not significant to most servers but
cujed [pass] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
cujed [repair] URL #5: internationalized domain names are compared in punycode form
cujed [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
cujed [repair] URL #7: default ports (80, 443) are usually dropped in canonical for
```

One example profile is included, under the name Sanekapi.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cujed only handles fragment fix for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Using cujed

This usage guide shows how to run cujed on URLs, from a one-off fragment fix check to a step in a CI job.

```sh
```

```python

```

## cujed examples

Worked examples for cujed: each one shows a small input with a fragment fix problem and the exact report it produces.

## Example 1

```
$ cujed sample1.txt
cujed: URL 1: warn (fragment fix)
```

Exit status: 1.

## Example 2

```
$ cujed sample2.txt
cujed: URL 2: fix (fragment fix)
```

## Example 3

```
$ cujed sample3.txt
cujed: URL 3: fix (fragment fix)
```

## cujed design notes

These design notes explain why cujed keeps its fragment fix report sorted, small and free of runtime dependencies.

Covers fragment fix for URLs. Out of scope: everything else.

Benchmarks run on a small harness named Suladeravim.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes, so this case is handled explicitly.

## cujed FAQ

Frequently asked questions about cujed, the Python helper for fragment fix on URLs, with short direct answers.

**Does cujed modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one URL at a time where the format allows, so memory stays roughly flat.

**Why only fragment fix?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to cujed are listed here, newest release first, following the fragment fix work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty URL.

Internally, the main processing pass is called Zolumezige.

## v0.1.0

First release of cujed: fragment fix checks with a sorted plain-text report and exit codes 0, 1 and 2.
