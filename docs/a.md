# vefom

vefom grew out of a script I kept copying between projects to handle wal scan in SQL statements.

vefom: compact sql utility for wal scan (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m vefom input.sql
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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N statements |

## Why

Two details cause most bugs here. First, a trailing semicolon is optional in some clients and required in others. Second, NULL comparisons need IS NULL, not =.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
vefom: statement 1: fix - a trailing semicolon is optional in some clients and require
vefom: statement 2: fix - NULL comparisons need IS NULL, not =
vefom: statement 3: ok - keywords are case-insensitive but identifiers may not be
vefom: statement 4: ok - comments can hide parts of a statement from naive splitters
vefom: statement 5: ok - string literals may contain semicolons
vefom: statement 6: warn - identifier quoting differs between dialects (double quotes, 
vefom: statement 7: fix - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
