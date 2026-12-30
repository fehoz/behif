# nopob

nopob handles fragment count for URLs with no configuration and no third-party packages.

nopob - fragment count for URLs, in Python


## Running it

```sh
python -m nopob sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |

## Sample output

```
nopob [note] URL #1: query parameter order is not significant to most servers but
nopob [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
nopob [note] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nopob [repair] URL #4: internationalized domain names are compared in punycode form
```
