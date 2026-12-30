# zefig

Use zefig when you want crypto diff on monetary amounts to fail loudly in CI instead of quietly in production. It answers in 26 ms.

Crypto diff checks for monetary amounts (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zefig sample.money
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
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: rounding rules (half-even vs half-up) change totals. Example two: ISO 4217 codes change when currencies are redenominated.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- A symbol like $ is shared by many currencies.
- Currencies have different minor units: JPY has none, KWD has three.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[WARN] zefig amount=1 rounding rules (half-even vs half-up) change totals
[WARN] zefig amount=2 ISO 4217 codes change when currencies are redenominated
[FIXABLE] zefig amount=3 splitting an amount three ways must place the leftover cent 
[OK] zefig amount=4 floating-point arithmetic cannot represent most decimal cent
[WARN] zefig amount=5 a symbol like $ is shared by many currencies
[OK] zefig amount=6 currencies have different minor units: JPY has none, KWD has
[FIXABLE] zefig amount=7 rounding rules (half-even vs half-up) change totals
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
