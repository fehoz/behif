# deliv

deliv checks SQL statements for index count problems and prints a short, stable report you can diff in CI.

deliv: compact sql utility for index count (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: identifier quoting differs between dialects (double quotes, backticks, brackets), and NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m deliv input.sql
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
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- String literals may contain semicolons.
- Comments can hide parts of a statement from naive splitters.
- A trailing semicolon is optional in some clients and required in others.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others.

## Example report

```
deliv: statement 1: warn - identifier quoting differs between dialects (double quotes, 
deliv: statement 2: warn - NULL comparisons need IS NULL, not =
deliv: statement 3: warn - keywords are case-insensitive but identifiers may not be
deliv: statement 4: ok - string literals may contain semicolons
deliv: statement 5: ok - comments can hide parts of a statement from naive splitters
deliv: statement 6: ok - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
