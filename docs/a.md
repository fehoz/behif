# buqiv

buqiv grew out of a script I kept copying between projects to handle keepalive sort in HTTP exchanges.

buqiv: compact http utility for keepalive sort (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Two details cause most bugs here. First, Vary: Origin is needed when the allowed origin depends on the request. Second, redirects drop or keep the method depending on the status code.

## Usage

```sh
python -m buqiv input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A 304 response carries no body, so validators matter.
- A CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
buqiv: request 1: ok - Vary: Origin is needed when the allowed origin depends on th
buqiv: request 2: fix - redirects drop or keep the method depending on the status co
buqiv: request 3: ok - header names are case-insensitive but some proxies still man
buqiv: request 4: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
buqiv: request 5: ok - a 304 response carries no body, so validators matter
buqiv: request 6: warn - a CORS preflight is only sent for non-simple methods or head
buqiv: request 7: fix - Vary: Origin is needed when the allowed origin depends on th
buqiv: request 8: ok - redirects drop or keep the method depending on the status co
buqiv: request 9: warn - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
