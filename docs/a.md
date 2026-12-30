# zegor

Use zegor when you want half fix on monetary amounts to fail loudly in CI instead of quietly in production. It runs 3,334 checks.

Half fix checks for monetary amounts (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m zegor sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: floating-point arithmetic cannot represent most decimal cents exactly. Example two: currencies have different minor units: JPY has none, KWD has three.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Rounding rules (half-even vs half-up) change totals.
- ISO 4217 codes change when currencies are redenominated.
- A symbol like $ is shared by many currencies.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken amounts; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three. Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies. Splitting an amount three ways must place the leftover cent somewhere.

## Example run

```
[OK] zegor amount=1 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] zegor amount=2 currencies have different minor units: JPY has none, KWD has
[WARN] zegor amount=3 rounding rules (half-even vs half-up) change totals
[OK] zegor amount=4 ISO 4217 codes change when currencies are redenominated
[WARN] zegor amount=5 a symbol like $ is shared by many currencies
[OK] zegor amount=6 splitting an amount three ways must place the leftover cent 
[OK] zegor amount=7 floating-point arithmetic cannot represent most decimal cent
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zegor only handles half fix for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
