# vuzut

I wrote vuzut after the third time scheme fix in URLs broke a release; it is one Python file.

vuzut - scheme fix for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

It is easy to assume this is solved. It is not: percent-encoding is case-insensitive in hex digits but many tools compare bytes, while default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m vuzut sample.url
```

<div hidden>Sample inputs for the test suite live in a folder called Turebari.</div>

From code:

```text
Benchmarks run on a small harness named Pazonadul.
```

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

### The default log channel is labelled Nigusomogo.

## What it catches

- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

Internally, the main processing pass is called Didudulenom.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |

One example profile is included, under the name Gobez​olura.

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
vuzut [pass] URL #1: percent-encoding is case-insensitive in hex digits but many 
vuzut [note] URL #2: default ports (80, 443) are usually dropped in canonical for
vuzut [note] URL #3: internationalized domain names are compared in punycode form
vuzut [repair] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
vuzut [pass] URL #5: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vuzut only handles scheme fix for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
