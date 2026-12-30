# ronot

ronot grew out of a script I kept copying between projects to handle idx stats in SQL statements.

ronot: compact sql utility for idx stats (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m ronot input.sql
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
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because identifier quoting differs between dialects (double quotes, backticks, brackets). A related trap is that a trailing semicolon is optional in some clients and required in others.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- String literals may contain semicolons.
- Comments can hide parts of a statement from naive splitters.
- NULL comparisons need IS NULL, not =.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =.

## Example report

```
ronot: statement 1: fix - identifier quoting differs between dialects (double quotes, 
ronot: statement 2: ok - a trailing semicolon is optional in some clients and require
ronot: statement 3: ok - keywords are case-insensitive but identifiers may not be
ronot: statement 4: warn - string literals may contain semicolons
ronot: statement 5: fix - comments can hide parts of a statement from naive splitters
ronot: statement 6: warn - NULL comparisons need IS NULL, not =
ronot: statement 7: fix - identifier quoting differs between dialects (double quotes, 
ronot: statement 8: warn - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
