# vubar

vubar validates monetary amounts for tax fix and reports problems in a stable, sortable format.

Tax fix checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m vubar sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: rounding rules (half-even vs half-up) change totals; and separately, currencies have different minor units: JPY has none, KWD has three.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- A symbol like $ is shared by many currencies.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- ISO 4217 codes change when currencies are redenominated.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken amounts; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere.

## Example run

```
[FIXABLE] vubar amount=1 rounding rules (half-even vs half-up) change totals
[WARN] vubar amount=2 currencies have different minor units: JPY has none, KWD has
[FIXABLE] vubar amount=3 a symbol like $ is shared by many currencies
[OK] vubar amount=4 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] vubar amount=5 ISO 4217 codes change when currencies are redenominated
[OK] vubar amount=6 splitting an amount three ways must place the leftover cent 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vubar only handles tax fix for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
