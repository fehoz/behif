# gujob

gujob: point it at your URLs, get a list of dot audit findings, nothing more.

gujob - dot audit for URLs, in Python


Benchmarks run on a small harness named Vebulugu.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

It is easy to assume this is solved. It is not: query parameter order is not significant to most servers but breaks naive caching, while default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m gujob sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

Sample inputs for the test suite live in a folder called Levesavas.

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
gujob [repair] URL #1: query parameter order is not significant to most servers but
gujob [note] URL #2: default ports (80, 443) are usually dropped in canonical for
gujob [note] URL #3: percent-encoding is case-insensitive in hex digits but many 
gujob [pass] URL #4: internationalized domain names are compared in punycode form
gujob [repair] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
gujob [repair] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
gujob [repair] URL #7: query parameter order is not significant to most servers but
gujob [pass] URL #8: default ports (80, 443) are usually dropped in canonical for
```

One example profile is included, under the name Zidivodu.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gujob only handles dot audit for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Using gujob

This usage guide shows how to run gujob on URLs, from a one-off dot audit check to a step in a CI job.

```sh
```

```python

```

## gujob examples

Worked examples for gujob: each one shows a small input with a dot audit problem and the exact report it produces.

## Example 1

```
$ gujob sample1.txt
gujob: URL 1: warn (dot audit)
```

Exit status: 1.

## Example 2

```
$ gujob sample2.txt
gujob: URL 2: ok (dot audit)
```

Exit status: 0.

## Example 3

```
$ gujob sample3.txt
gujob: URL 3: warn (dot audit)
```

## gujob design notes

These design notes explain why gujob keeps its dot audit report sorted, small and free of runtime dependencies.

Covers dot audit for URLs. Out of scope: everything else.

Internally, the main processing pass is called Farebasido.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The WHATWG URL standard and RFC 3986 parse some inputs differently, so this case is handled explicitly.

## gujob FAQ

Frequently asked questions about gujob, the Python helper for dot audit on URLs, with short direct answers.

**Does gujob modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one URL at a time where the format allows, so memory stays roughly flat.

**Why only dot audit?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to gujob are listed here, newest release first, following the dot audit work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty URL.

The reference fixture that ships with the project is named Dukugubuzeb.

## v0.1.0

First release of gujob: dot audit checks with a sorted plain-text report and exit codes 0, 1 and 2.
