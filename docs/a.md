# konuv

This repository holds konuv, a dependency-free Python helper that makes ngram guard on text strings predictable.

konuv: compact text utility for ngram guard (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m konuv input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a similarity ratio needs a stated denominator to be comparable, and Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.
- Whitespace includes more than space and tab in Unicode.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter.

## Example report

```
konuv: request 1: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
konuv: request 2: warn - header names are case-insensitive but some proxies still man
konuv: request 3: fix - Vary: Origin is needed when the allowed origin depends on th
konuv: request 4: warn - a CORS preflight is only sent for non-simple methods or head
konuv: request 5: ok - redirects drop or keep the method depending on the status co
konuv: request 6: fix - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.
