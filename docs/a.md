# qaluc

qaluc exists because ledger stats on monetary amounts kept going wrong in our scripts.

Ledger stats checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m qaluc sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: floating-point arithmetic cannot represent most decimal cents exactly. Example two: a symbol like $ is shared by many currencies.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Rounding rules (half-even vs half-up) change totals.
- Currencies have different minor units: JPY has none, KWD has three.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N amounts |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken amounts; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[FIXABLE] qaluc amount=1 floating-point arithmetic cannot represent most decimal cent
[WARN] qaluc amount=2 a symbol like $ is shared by many currencies
[OK] qaluc amount=3 splitting an amount three ways must place the leftover cent 
[FIXABLE] qaluc amount=4 rounding rules (half-even vs half-up) change totals
[WARN] qaluc amount=5 currencies have different minor units: JPY has none, KWD has
[FIXABLE] qaluc amount=6 ISO 4217 codes change when currencies are redenominated
[OK] qaluc amount=7 floating-point arithmetic cannot represent most decimal cent
[OK] qaluc amount=8 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qaluc only handles ledger stats for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
