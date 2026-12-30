# juget

juget grew out of a script I kept copying between projects to handle trim diff in text strings.

juget: compact text utility for trim diff (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: whitespace includes more than space and tab in Unicode, and grapheme clusters, not code points, are what users see as characters.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m juget input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N strings |

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Case folding is not the same as lowercasing for some scripts.
- A similarity ratio needs a stated denominator to be comparable.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. Case folding is not the same as lowercasing for some scripts. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
juget: string 1: warn - whitespace includes more than space and tab in Unicode
juget: string 2: ok - grapheme clusters, not code points, are what users see as ch
juget: string 3: fix - the longest common subsequence is quadratic in time without 
juget: string 4: warn - case folding is not the same as lowercasing for some scripts
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

juget only handles trim diff for text strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
