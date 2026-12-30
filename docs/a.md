# wupuf

I wrote wupuf after the third time utm trace in URLs broke a release; it is one Python file.

wupuf - utm trace for URLs, in Python

## Running it

```sh
python -m wupuf sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: a path of /a/../b normalizes to /b, which some proxies skip, while default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed URLs are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
wupuf [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
wupuf [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
wupuf [pass] URL #3: query parameter order is not significant to most servers but
wupuf [repair] URL #4: internationalized domain names are compared in punycode form
wupuf [note] URL #5: percent-encoding is case-insensitive in hex digits but many 
wupuf [note] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
wupuf [repair] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
wupuf [repair] URL #8: default ports (80, 443) are usually dropped in canonical for
wupuf [note] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
