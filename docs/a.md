# biked

biked checks CSV files for delim lint problems and prints a short, stable report you can diff in CI.

biked: compact csv utility for delim lint (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Two details cause most bugs here. First, mixed line endings appear when files are concatenated. Second, header names often differ only in case, spaces or punctuation.

## Usage

```sh
python -m biked input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Excel adds a BOM and may use semicolons in some locales.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N rows |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. Empty trailing columns change the field count per row. Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
biked: row 1: ok - mixed line endings appear when files are concatenated
biked: row 2: fix - header names often differ only in case, spaces or punctuatio
biked: row 3: fix - empty trailing columns change the field count per row
biked: row 4: warn - Excel adds a BOM and may use semicolons in some locales
biked: row 5: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
biked: row 6: ok - numeric-looking IDs lose leading zeros when opened in spread
biked: row 7: ok - mixed line endings appear when files are concatenated
biked: row 8: fix - header names often differ only in case, spaces or punctuatio
biked: row 9: fix - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

biked only handles delim lint for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
