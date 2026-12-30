# qexoc

qexoc is a small Python tool for page scan on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

qexoc: compact sql utility for page scan (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qexoc input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N statements |

## Why

The tool exists because keywords are case-insensitive but identifiers may not be. A related trap is that a trailing semicolon is optional in some clients and required in others.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- NULL comparisons need IS NULL, not =.
- String literals may contain semicolons.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters.

## Example report

```
qexoc: statement 1: fix - keywords are case-insensitive but identifiers may not be
qexoc: statement 2: warn - a trailing semicolon is optional in some clients and require
qexoc: statement 3: warn - identifier quoting differs between dialects (double quotes, 
qexoc: statement 4: ok - NULL comparisons need IS NULL, not =
qexoc: statement 5: warn - string literals may contain semicolons
qexoc: statement 6: warn - comments can hide parts of a statement from naive splitters
qexoc: statement 7: fix - keywords are case-insensitive but identifiers may not be
qexoc: statement 8: warn - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
