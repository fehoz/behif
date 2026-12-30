# qekir

qekir validates monetary amounts for ledger score and reports problems in a stable, sortable format.

Ledger score checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m qekir sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N amounts |
| `--stop` | halt after the first failing check |

## The problem

Splitting an amount three ways must place the leftover cent somewhere. That alone justifies a check. Add the fact that ISO 4217 codes change when currencies are redenominated.

## Checks

- Rounding rules (half-even vs half-up) change totals.
- A symbol like $ is shared by many currencies.
- Floating-point arithmetic cannot represent most decimal cents exactly.

## Common questions

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[OK] qekir amount=1 splitting an amount three ways must place the leftover cent 
[OK] qekir amount=2 ISO 4217 codes change when currencies are redenominated
[OK] qekir amount=3 rounding rules (half-even vs half-up) change totals
[WARN] qekir amount=4 a symbol like $ is shared by many currencies
[OK] qekir amount=5 floating-point arithmetic cannot represent most decimal cent
[WARN] qekir amount=6 currencies have different minor units: JPY has none, KWD has
[OK] qekir amount=7 splitting an amount three ways must place the leftover cent 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qekir only handles ledger score for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
