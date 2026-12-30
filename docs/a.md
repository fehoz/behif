# xugib

This repository holds xugib, a dependency-free Python helper that makes fts lint on SQL statements predictable.

xugib: compact sql utility for fts lint (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because identifier quoting differs between dialects (double quotes, backticks, brackets). A related trap is that string literals may contain semicolons.

## Usage

```sh
python -m xugib input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons. NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be.

## Example report

```
xugib: statement 1: fix - identifier quoting differs between dialects (double quotes, 
xugib: statement 2: fix - string literals may contain semicolons
xugib: statement 3: ok - NULL comparisons need IS NULL, not =
xugib: statement 4: ok - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

xugib only handles fts lint for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
