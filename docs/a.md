# bugoc

bugoc checks SQL statements for view score problems and prints a short, stable report you can diff in CI.

bugoc: compact sql utility for view score (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bugoc input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because a trailing semicolon is optional in some clients and required in others. A related trap is that identifier quoting differs between dialects (double quotes, backticks, brackets).

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.
- String literals may contain semicolons.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters.

## Example report

```
bugoc: statement 1: ok - a trailing semicolon is optional in some clients and require
bugoc: statement 2: ok - identifier quoting differs between dialects (double quotes, 
bugoc: statement 3: warn - keywords are case-insensitive but identifiers may not be
bugoc: statement 4: ok - NULL comparisons need IS NULL, not =
bugoc: statement 5: ok - string literals may contain semicolons
bugoc: statement 6: fix - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
