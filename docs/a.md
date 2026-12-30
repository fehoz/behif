# riwos

riwos grew out of a script I kept copying between projects to handle keepalive lint in HTTP exchanges.

riwos: compact http utility for keepalive lint (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because Access-Control-Allow-Origin cannot be '*' when credentials are included. A related trap is that header names are case-insensitive but some proxies still mangle them.

## Usage

```sh
python -m riwos input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- Redirects drop or keep the method depending on the status code.
- A CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N requests |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter.

## Example report

```
riwos: request 1: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
riwos: request 2: warn - header names are case-insensitive but some proxies still man
riwos: request 3: warn - Vary: Origin is needed when the allowed origin depends on th
riwos: request 4: ok - redirects drop or keep the method depending on the status co
riwos: request 5: warn - a CORS preflight is only sent for non-simple methods or head
riwos: request 6: ok - a 304 response carries no body, so validators matter
riwos: request 7: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
riwos: request 8: fix - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
