# zecuk

Use zecuk when you want symbol score on monetary amounts to fail loudly in CI instead of quietly in production.

Symbol score checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zecuk sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: currencies have different minor units: JPY has none, KWD has three; and separately, ISO 4217 codes change when currencies are redenominated.

## Checks

- Rounding rules (half-even vs half-up) change totals.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Splitting an amount three ways must place the leftover cent somewhere.
- A symbol like $ is shared by many currencies.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies.

## Example run

```
[OK] zecuk amount=1 currencies have different minor units: JPY has none, KWD has
[WARN] zecuk amount=2 ISO 4217 codes change when currencies are redenominated
[WARN] zecuk amount=3 rounding rules (half-even vs half-up) change totals
[FIXABLE] zecuk amount=4 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] zecuk amount=5 splitting an amount three ways must place the leftover cent 
[OK] zecuk amount=6 a symbol like $ is shared by many currencies
[OK] zecuk amount=7 currencies have different minor units: JPY has none, KWD has
[FIXABLE] zecuk amount=8 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
