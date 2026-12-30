# xikog

xikog was first drafted as note v3fath. xikog checks HTTP exchanges for via report problems and prints a short, stable report you can diff in CI.

xikog: compact http utility for via report (python)

Two details cause most bugs here. First, redirects drop or keep the method depending on the status code. Second, header names are case-insensitive but some proxies still mangle them.

```sh
python -m xikog input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

- Vary: Origin is needed when the allowed origin depends on the request.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A 304 response carries no body, so validators matter.

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

Locale-specific formats are detected but not converted.

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers.

```
xikog: request 1: ok - redirects drop or keep the method depending on the status co
xikog: request 2: warn - header names are case-insensitive but some proxies still man
xikog: request 3: fix - Vary: Origin is needed when the allowed origin depends on th
xikog: request 4: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
```

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

- 0.1.0: first release.

xikog only handles via report for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
