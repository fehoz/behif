# hilur

hilur grew out of a script I kept copying between projects to handle width diff in CSV files.

hilur: compact csv utility for width diff (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because RFC 4180 is followed loosely; quoted newlines inside fields are common. A related trap is that Excel adds a BOM and may use semicolons in some locales.

## Usage

```sh
python -m hilur input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.
- Header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation.

## Example report

```
hilur: row 1: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
hilur: row 2: fix - Excel adds a BOM and may use semicolons in some locales
hilur: row 3: ok - numeric-looking IDs lose leading zeros when opened in spread
hilur: row 4: ok - empty trailing columns change the field count per row
hilur: row 5: ok - mixed line endings appear when files are concatenated
hilur: row 6: ok - header names often differ only in case, spaces or punctuatio
hilur: row 7: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
hilur: row 8: ok - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
