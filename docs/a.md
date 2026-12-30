# koper

koper checks SQL statements for pragma map problems and prints a short, stable report you can diff in CI.

koper: compact sql utility for pragma map (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: NULL comparisons need IS NULL, not =, and a trailing semicolon is optional in some clients and required in others.

## Usage

```sh
python -m koper input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Keywords are case-insensitive but identifiers may not be.
- String literals may contain semicolons.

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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons.

## Example report

```
koper: statement 1: fix - NULL comparisons need IS NULL, not =
koper: statement 2: warn - a trailing semicolon is optional in some clients and require
koper: statement 3: fix - comments can hide parts of a statement from naive splitters
koper: statement 4: fix - identifier quoting differs between dialects (double quotes, 
koper: statement 5: warn - keywords are case-insensitive but identifiers may not be
koper: statement 6: warn - string literals may contain semicolons
koper: statement 7: ok - NULL comparisons need IS NULL, not =
koper: statement 8: warn - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
