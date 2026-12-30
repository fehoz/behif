# wirup

wirup grew out of a script I kept copying between projects to handle bom fix in CSV files.

wirup: compact csv utility for bom fix (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Two details cause most bugs here. First, empty trailing columns change the field count per row. Second, mixed line endings appear when files are concatenated.

## Usage

```sh
python -m wirup input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets. RFC 4180 is followed loosely; quoted newlines inside fields are common. Header names often differ only in case, spaces or punctuation.

## Example report

```
wirup: row 1: fix - empty trailing columns change the field count per row
wirup: row 2: fix - mixed line endings appear when files are concatenated
wirup: row 3: fix - Excel adds a BOM and may use semicolons in some locales
wirup: row 4: fix - numeric-looking IDs lose leading zeros when opened in spread
wirup: row 5: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
wirup: row 6: warn - header names often differ only in case, spaces or punctuatio
wirup: row 7: fix - empty trailing columns change the field count per row
wirup: row 8: warn - mixed line endings appear when files are concatenated
wirup: row 9: ok - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
