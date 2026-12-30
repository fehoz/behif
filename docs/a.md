# muwif

muwif is a small Python tool for sci count on CSV files: it reads input, reports what it finds, and exits with a clear status code.

muwif: compact csv utility for sci count (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m muwif input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, header names often differ only in case, spaces or punctuation. Second, mixed line endings appear when files are concatenated.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales.

## Example report

```
muwif: row 1: fix - header names often differ only in case, spaces or punctuatio
muwif: row 2: ok - mixed line endings appear when files are concatenated
muwif: row 3: ok - empty trailing columns change the field count per row
muwif: row 4: ok - numeric-looking IDs lose leading zeros when opened in spread
muwif: row 5: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
muwif: row 6: ok - Excel adds a BOM and may use semicolons in some locales
muwif: row 7: warn - header names often differ only in case, spaces or punctuatio
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
