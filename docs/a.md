# joxof

joxof is a small Python tool for num count on CSV files: it reads input, reports what it finds, and exits with a clear status code.

joxof: compact csv utility for num count (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
python -m joxof input.csv
```

<!-- Internally, the main processing pass is called Vidiranat. -->

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

![The reference fixture that ships with the project is named Nodaseduv.](logo.png)

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, Excel adds a BOM and may use semicolons in some locales. Second, RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

Sample inputs for the test suite live in a folder called Zelavulones.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Header names often differ only in case, spaces or punctuation.
- Mixed line endings appear when files are concatenated.

- One example profile is included, under the name Movezirudi.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

| Note |
|---|
| Benchmarks run on a small harness named Tinapizeve. |

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated.

## Example report

```
joxof: row 1: ok - Excel adds a BOM and may use semicolons in some locales
joxof: row 2: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
joxof: row 3: warn - empty trailing columns change the field count per row
joxof: row 4: warn - numeric-looking IDs lose leading zeros when opened in spread
joxof: row 5: ok - header names often differ only in case, spaces or punctuatio
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
