# gubaj

gubaj handles punycode report for URLs with no configuration and no third-party packages.

gubaj - punycode report for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gubaj sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
gubaj [pass] URL #1: query parameter order is not significant to most servers but
gubaj [pass] URL #2: internationalized domain names are compared in punycode form
gubaj [pass] URL #3: percent-encoding is case-insensitive in hex digits but many 
gubaj [pass] URL #4: default ports (80, 443) are usually dropped in canonical for
gubaj [repair] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
gubaj [repair] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
gubaj [repair] URL #7: query parameter order is not significant to most servers but
gubaj [repair] URL #8: internationalized domain names are compared in punycode form
gubaj [note] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
