# cebox

This repository holds cebox, a dependency-free Python helper that makes hsts sort on HTTP exchanges predictable.

cebox: compact http utility for hsts sort (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
python -m cebox input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, a 304 response carries no body, so validators matter. Second, redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Vary: Origin is needed when the allowed origin depends on the request.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
cebox: request 1: ok - a 304 response carries no body, so validators matter
cebox: request 2: fix - redirects drop or keep the method depending on the status co
cebox: request 3: warn - header names are case-insensitive but some proxies still man
cebox: request 4: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
cebox: request 5: fix - Vary: Origin is needed when the allowed origin depends on th
cebox: request 6: warn - a CORS preflight is only sent for non-simple methods or head
cebox: request 7: warn - a 304 response carries no body, so validators matter
cebox: request 8: fix - redirects drop or keep the method depending on the status co
cebox: request 9: ok - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
