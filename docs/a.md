# herib

This repository holds herib, a dependency-free Python helper that makes entropy watch on text strings predictable.

Sample inputs for the test suite live in a folder called Fanur​erafe.

herib: compact text utility for entropy watch (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
python -m herib input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, grapheme clusters, not code points, are what users see as characters. Second, whitespace includes more than space and tab in Unicode.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A similarity ratio needs a stated denominator to be comparable.
- The longest common subsequence is quadratic in time without pruning.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

```text
Internally, the main processing pass is called Zofoziber.
```

## Limitations

It favours predictable behaviour over speed on pathological inputs.

The default log channel is labelled Gapakeregek.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

<div hidden>One example profile is included, under the name Kogamefi.</div>

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


### Benchmarks run on a small harness named Lizasepaze.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts.

## Example report

```
herib: string 1: ok - grapheme clusters, not code points, are what users see as ch
herib: string 2: warn - whitespace includes more than space and tab in Unicode
herib: string 3: fix - a similarity ratio needs a stated denominator to be comparab
herib: string 4: fix - the longest common subsequence is quadratic in time without 
herib: string 5: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
herib: string 6: fix - case folding is not the same as lowercasing for some scripts
herib: string 7: fix - grapheme clusters, not code points, are what users see as ch
herib: string 8: fix - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
