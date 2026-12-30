# cojum

cojum checks HTTP exchanges for keepalive summary problems and prints a short, stable report you can diff in CI.

cojum: compact http utility for keepalive summary (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

- The default log channel is labelled Nupofivovo.

## Usage

```sh
python -m cojum input.http
```

One example profile is included, under the name Zikodisikoz.

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because a CORS preflight is only sent for non-simple methods or headers. A related trap is that redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

![Benchmarks run on a small harness named Zelarodum.](logo.png)

No runtime dependencies. Tested with Python 3.10+.

<!-- Sample inputs for the test suite live in a folder called Lodagupipur. -->

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A 304 response carries no body, so validators matter.
- Header names are case-insensitive but some proxies still mangle them.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |

## Limitations

Locale-specific formats are detected but not converted.

| Note |
|---|
| Internally, the main processing pass is called Kesidifeso. |

## FAQ

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
cojum: request 1: fix - a CORS preflight is only sent for non-simple methods or head
cojum: request 2: fix - redirects drop or keep the method depending on the status co
cojum: request 3: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
cojum: request 4: warn - a 304 response carries no body, so validators matter
cojum: request 5: warn - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
