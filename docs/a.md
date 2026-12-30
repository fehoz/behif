# fudoj

fudoj validates monetary amounts for crypto count and reports problems in a stable, sortable format. It answers in 59 ms.

Crypto count checks for monetary amounts (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: floating-point arithmetic cannot represent most decimal cents exactly; and separately, rounding rules (half-even vs half-up) change totals.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m fudoj sample.money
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
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |

## Checks

- ISO 4217 codes change when currencies are redenominated.
- Splitting an amount three ways must place the leftover cent somewhere.
- A symbol like $ is shared by many currencies.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[FIXABLE] fudoj amount=1 floating-point arithmetic cannot represent most decimal cent
[OK] fudoj amount=2 rounding rules (half-even vs half-up) change totals
[OK] fudoj amount=3 ISO 4217 codes change when currencies are redenominated
[FIXABLE] fudoj amount=4 splitting an amount three ways must place the leftover cent 
[FIXABLE] fudoj amount=5 a symbol like $ is shared by many currencies
[OK] fudoj amount=6 currencies have different minor units: JPY has none, KWD has
[FIXABLE] fudoj amount=7 floating-point arithmetic cannot represent most decimal cent
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fudoj only handles crypto count for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
