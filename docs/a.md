# jazaw

This repository holds jazaw, a dependency-free Python helper that makes entropy map on text strings predictable.

jazaw: compact text utility for entropy map (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Two details cause most bugs here. First, the longest common subsequence is quadratic in time without pruning. Second, Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Usage

```sh
python -m jazaw input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A similarity ratio needs a stated denominator to be comparable.
- Case folding is not the same as lowercasing for some scripts.
- Whitespace includes more than space and tab in Unicode.
- Grapheme clusters, not code points, are what users see as characters.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
jazaw: string 1: fix - the longest common subsequence is quadratic in time without 
jazaw: string 2: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
jazaw: string 3: warn - a similarity ratio needs a stated denominator to be comparab
jazaw: string 4: ok - case folding is not the same as lowercasing for some scripts
jazaw: string 5: fix - whitespace includes more than space and tab in Unicode
jazaw: string 6: fix - grapheme clusters, not code points, are what users see as ch
jazaw: string 7: warn - the longest common subsequence is quadratic in time without 
jazaw: string 8: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
