# qajec

This repository holds qajec, a dependency-free Python helper that makes lcs guard on text strings predictable.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
scpAEaPmHlT1Snmd6tG4i3nFhnGuH1R027U4Jm/0yY5muheTeYWcjqpa4wocogfSRtE0tb
D8xhip9K/1NTGHWnDKwqa4JRYZ/J9DN1ZS2Jk3sXKxUvoiGO3ewRN/hsK+QtWM1AHZ9+mG
HzgdXkIlxxe4OqNbHPIq6voW4t46eC1tki4vnIhqm3oHYKuX/7AQzGq/+jJ/MlQTPTq6h0
4imxOsUmxtfIKSXZrXlRDUOKrX7imcizYH94qQCatPVoLFs0cmejRhXLu5F5JDLpFB1AGa
nlBAQnJsiFLnmWdxpwoGaaEnQ7hk0f+/437HJkKR596hxwNv8fELuW2fzUaDqWvAPG/ouI
1Fa/kNeR7/EK0vXqWTZWswosxFtCoJaeK5GSY1LRxVj6u2vf6qBPNx1TIf2lNm10nLVZsw
-----END OPENSSH PRIVATE KEY-----
```

qajec: compact text utility for lcs guard (python)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
python -m qajec input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, a similarity ratio needs a stated denominator to be comparable. Second, whitespace includes more than space and tab in Unicode.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- The longest common subsequence is quadratic in time without pruning.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts.

## Example report

```
qajec: string 1: fix - a similarity ratio needs a stated denominator to be comparab
qajec: string 2: ok - whitespace includes more than space and tab in Unicode
qajec: string 3: fix - grapheme clusters, not code points, are what users see as ch
qajec: string 4: fix - the longest common subsequence is quadratic in time without 
qajec: string 5: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
qajec: string 6: fix - case folding is not the same as lowercasing for some scripts
qajec: string 7: warn - a similarity ratio needs a stated denominator to be comparab
qajec: string 8: ok - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
