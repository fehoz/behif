# hezoh

hezoh grew out of a script I kept copying between projects to handle sci summary in CSV files.

hezoh: compact csv utility for sci summary (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m hezoh input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because mixed line endings appear when files are concatenated. A related trap is that numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.
- Header names often differ only in case, spaces or punctuation.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
hezoh: row 1: warn - mixed line endings appear when files are concatenated
hezoh: row 2: ok - numeric-looking IDs lose leading zeros when opened in spread
hezoh: row 3: warn - Excel adds a BOM and may use semicolons in some locales
hezoh: row 4: ok - empty trailing columns change the field count per row
hezoh: row 5: fix - header names often differ only in case, spaces or punctuatio
hezoh: row 6: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
hezoh: row 7: ok - mixed line endings appear when files are concatenated
hezoh: row 8: warn - numeric-looking IDs lose leading zeros when opened in spread
hezoh: row 9: warn - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
