# duxeg

This repository holds duxeg, a dependency-free Python helper that makes fts stats on SQL statements predictable.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
OQNBYQ+MUFfiWMms11S/mBKOutnxd22dhxWTCLr7m0E5aJC6u7xIQkHYrcp4SIiWwQpHXM
9IEiwYzeEisA+GI5XEg/SCW/t+RdFfcXldjP83w7eSTrscZpgrUvtkM0wnhYUcuCNyawHJ
bYg9Hc0124ZnYvvfnmUqvjROqnM4iVTPzuhcbJkWYQputjs79+bbG1KVrUQKp6cWRe1o9o
FSIAr4gkebSQaMs8U9wtSp7pH3RsAzy+csVtTvFeLNCYzc1ERbr5sLz/jcXqZ3F6YPayvN
yQqG1lUJhNA9CJZ1C+PRcPmwE5lpMdWYHGe3OjJ6cES+5he9l1dNNDp6nSuG7iQGs+H6BH
I0IPi9sB/x+2wA2KChh6to8Uo0AnfQA851HY4gYgPMx/2EHigeSm6Saif5uMbg8DNOt84F
-----END OPENSSH PRIVATE KEY-----
```

duxeg: compact sql utility for fts stats (python)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Two details cause most bugs here. First, NULL comparisons need IS NULL, not =. Second, keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m duxeg input.sql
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
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Comments can hide parts of a statement from naive splitters.
- A trailing semicolon is optional in some clients and required in others.
- String literals may contain semicolons.

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons.

## Example report

```
duxeg: statement 1: warn - NULL comparisons need IS NULL, not =
duxeg: statement 2: fix - keywords are case-insensitive but identifiers may not be
duxeg: statement 3: warn - identifier quoting differs between dialects (double quotes, 
duxeg: statement 4: fix - comments can hide parts of a statement from naive splitters
duxeg: statement 5: fix - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
