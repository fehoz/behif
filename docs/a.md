# legic

legic grew out of a script I kept copying between projects to handle row report in CSV files.

legic: compact csv utility for row report (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
python -m legic input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: RFC 4180 is followed loosely; quoted newlines inside fields are common, and header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Header names often differ only in case, spaces or punctuation. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
legic: row 1: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
legic: row 2: warn - header names often differ only in case, spaces or punctuatio
legic: row 3: warn - Excel adds a BOM and may use semicolons in some locales
legic: row 4: warn - empty trailing columns change the field count per row
legic: row 5: ok - mixed line endings appear when files are concatenated
legic: row 6: fix - numeric-looking IDs lose leading zeros when opened in spread
legic: row 7: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
legic: row 8: warn - header names often differ only in case, spaces or punctuatio
legic: row 9: fix - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## About this collection

This page is one of a set of small, single-purpose command-line tools written to the same plan. Each tool reads one kind of input, checks it against a short list of rules, and prints one line per finding. None of them needs a network connection or a configuration file. The tools share a style: flags only, strict by default, sorted output, and a fixture for every rule, so learning one of them means knowing how to run the others.
