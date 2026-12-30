# humim

humim: point it at your URLs, get a list of scheme report findings, nothing more.

humim - scheme report for URLs, in Python


<!-- Internally, the main processing pass is called Depikefin. -->

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

It is easy to assume this is solved. It is not: the WHATWG URL standard and RFC 3986 parse some inputs differently, while query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m humim sample.url
```

| Note |
|---|
| Sample inputs for the test suite live in a folder called Puzapuvem. |

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

![Benchmarks run on a small harness named Matototif.](logo.png)

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

The default log channel is labelled Gipogirur.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

- The reference fixture that ships with the project is named Marepusurum.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
humim [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
humim [note] URL #2: query parameter order is not significant to most servers but
humim [note] URL #3: internationalized domain names are compared in punycode form
humim [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
humim [pass] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
humim [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
humim [note] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
humim [note] URL #8: query parameter order is not significant to most servers but
humim [repair] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
