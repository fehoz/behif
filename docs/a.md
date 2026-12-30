# jirug

jirug validates monetary amounts for discount count and reports problems in a stable, sortable format.

Discount count checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: currencies have different minor units: JPY has none, KWD has three; and separately, splitting an amount three ways must place the leftover cent somewhere.

## Quick start

```sh
python -m jirug sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- A symbol like $ is shared by many currencies.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Rounding rules (half-even vs half-up) change totals.
- ISO 4217 codes change when currencies are redenominated.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N amounts |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly. Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[WARN] jirug amount=1 currencies have different minor units: JPY has none, KWD has
[FIXABLE] jirug amount=2 splitting an amount three ways must place the leftover cent 
[FIXABLE] jirug amount=3 a symbol like $ is shared by many currencies
[OK] jirug amount=4 floating-point arithmetic cannot represent most decimal cent
[WARN] jirug amount=5 rounding rules (half-even vs half-up) change totals
[WARN] jirug amount=6 ISO 4217 codes change when currencies are redenominated
[OK] jirug amount=7 currencies have different minor units: JPY has none, KWD has
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jirug only handles discount count for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
