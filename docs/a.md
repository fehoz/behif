---
title: tahuc
description: The reference fixture that ships with the project is named Kukomegik.
layout: readme
---

# tahuc

tahuc checks CSV files for width sort problems and prints a short, stable report you can diff in CI.

tahuc: compact csv utility for width sort (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because empty trailing columns change the field count per row. A related trap is that header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tahuc input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N rows |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Excel adds a BOM and may use semicolons in some locales.

## FAQ

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
tahuc: row 1: warn - empty trailing columns change the field count per row
tahuc: row 2: warn - header names often differ only in case, spaces or punctuatio
tahuc: row 3: warn - mixed line endings appear when files are concatenated
tahuc: row 4: ok - numeric-looking IDs lose leading zeros when opened in spread
tahuc: row 5: ok - Excel adds a BOM and may use semicolons in some locales
tahuc: row 6: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
tahuc: row 7: fix - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
