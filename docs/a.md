# roleg

roleg validates monetary amounts for invoice count and reports problems in a stable, sortable format.

Invoice count checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

ISO 4217 codes change when currencies are redenominated. That alone justifies a check. Add the fact that splitting an amount three ways must place the leftover cent somewhere.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m roleg sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Checks

- Floating-point arithmetic cannot represent most decimal cents exactly.
- A symbol like $ is shared by many currencies.
- Rounding rules (half-even vs half-up) change totals.
- Currencies have different minor units: JPY has none, KWD has three.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[WARN] roleg amount=1 ISO 4217 codes change when currencies are redenominated
[WARN] roleg amount=2 splitting an amount three ways must place the leftover cent 
[FIXABLE] roleg amount=3 floating-point arithmetic cannot represent most decimal cent
[WARN] roleg amount=4 a symbol like $ is shared by many currencies
[FIXABLE] roleg amount=5 rounding rules (half-even vs half-up) change totals
[WARN] roleg amount=6 currencies have different minor units: JPY has none, KWD has
[OK] roleg amount=7 ISO 4217 codes change when currencies are redenominated
[FIXABLE] roleg amount=8 splitting an amount three ways must place the leftover cent 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
