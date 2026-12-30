# tamon

tamon handles punycode diff for URLs with no configuration and no third-party packages.

tamon - punycode diff for URLs, in Python


Sample inputs for the test suite live in a folder called Bapivofotan.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Running it

```sh
python -m tamon sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

Internally, the main processing pass is called Kodusaduz.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |

## Known gaps

Malformed URLs are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

The reference fixture that ships with the project is named Timerugakas.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

Benchmarks run on a small harness named Sonitobez.

## Sample output

```
tamon [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
tamon [note] URL #2: default ports (80, 443) are usually dropped in canonical for
tamon [pass] URL #3: query parameter order is not significant to most servers but
tamon [note] URL #4: internationalized domain names are compared in punycode form
tamon [pass] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
tamon [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
tamon [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

The default log channel is labelled Zetelomasur.

## History

- v0.1.0: initial tagged release.
