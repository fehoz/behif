# gadup

gadup was first drafted as note 3kdjz9. This repository holds gadup, a dependency-free Python helper that makes auth trace on HTTP exchanges predictable.

gadup: compact http utility for auth trace (python)

The tool exists because header names are case-insensitive but some proxies still mangle them. A related trap is that Vary: Origin is needed when the allowed origin depends on the request.

```sh
python -m gadup input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Redirects drop or keep the method depending on the status code.
- A CORS preflight is only sent for non-simple methods or headers.

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |

It does not try to repair every malformed request; it reports what it cannot handle.

Small pull requests with a test case are welcome.

Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter.

```
gadup: request 1: fix - header names are case-insensitive but some proxies still man
gadup: request 2: fix - Vary: Origin is needed when the allowed origin depends on th
gadup: request 3: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
gadup: request 4: ok - redirects drop or keep the method depending on the status co
gadup: request 5: fix - a CORS preflight is only sent for non-simple methods or head
```

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

- 0.1.0: first release.

gadup only handles auth trace for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
